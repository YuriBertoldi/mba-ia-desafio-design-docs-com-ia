# FDD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Status** | Pronto para implementação, com pontos de revisão marcados como _(proposta)_ |
| **Data** | 2026-12-09 |
| **Proposta e decisões** | [RFC](RFC.md) · [ADR-001 a ADR-007](adrs/) |
| **Produto** | [PRD](PRD.md) |
| **Rastreabilidade** | [TRACKER](TRACKER.md) (IDs `FDD-*`) |

> **Convenções**
> - Caminhos marcados com **(novo)** são arquivos a criar. Os demais existem hoje no repositório.
> - Itens marcados com _(proposta)_ não foram fechados na reunião. Eles completam a especificação e precisam de validação na revisão do RFC.
> - Todos os endpoints ficam sob `/api/v1`, porque o `src/app.ts` monta o roteador em `app.use('/api/v1', ...)`. Por isso o `GET /webhooks/:id/deliveries` da reunião vira `/api/v1/webhooks/:id/deliveries`.

---

## 1. Contexto e motivação técnica

Clientes B2B fazem polling no `GET /api/v1/orders` para descobrir mudanças de status ([09:00] Marcos). A feature substitui esse polling por notificações HTTP outbound ([09:02] Marcos, [09:03] Sofia), entregues em menos de 10 s ([09:02] Marcos).

O ponto de partida técnico é o `OrderService.changeStatus` (`src/modules/orders/order.service.ts`). Ele roda num `prisma.$transaction` que valida a transição com `canTransition` (`src/modules/orders/order.status.ts`), debita ou repõe estoque, atualiza `orders.status` e grava `order_status_history`. Notificar o cliente nessa transação por HTTP é inviável ([09:04] Bruno). Notificar fora dela, sem outbox, perde a garantia de que o evento existe ([09:41] Diego).

## 2. Objetivos técnicos

| ID | Objetivo | Meta | Origem |
|---|---|---|---|
| FDD-OBJ-01 | Latência entre o commit da mudança de status e o primeiro envio | ≤ 10 s; intervalo de polling de 2 s | [09:02] Marcos, [09:09] Diego |
| FDD-OBJ-02 | Atomicidade entre a mudança de status e o evento | 0 casos de status alterado sem evento (e vice-versa) | [09:40] Bruno |
| FDD-OBJ-03 | Janela de recuperação automática para cliente fora do ar | ~14 h 36 min (1m+5m+30m+2h+12h) | [09:17] Diego |
| FDD-OBJ-04 | Nenhuma dependência nova de infraestrutura ou de npm | MySQL, Prisma e Pino existentes; `node:crypto` e `fetch` nativos | [09:07] Diego, [09:29] Bruno |
| FDD-OBJ-05 | Ordenação por pedido com um único worker | Eventos de um mesmo `order_id` e endpoint entregues em ordem de `created_at` | [09:12] Diego, [09:13] Larissa |

## 3. Escopo e exclusões

**Dentro do escopo**

- Tabelas `webhook_endpoints`, `webhook_outbox`, `webhook_deliveries` e `webhook_dead_letter`.
- `publishWebhookEvent` chamado em `changeStatus`.
- Worker `src/worker.ts` **(novo)**.
- Endpoints de CRUD, rotação de secret, histórico de entregas e replay da DLQ.
- Assinatura HMAC-SHA256.
- Retry, DLQ, logs e métricas.

**Fora do escopo** (com origem)

| ID | Exclusão | Origem |
|---|---|---|
| FDD-EXC-01 | Webhooks inbound (cliente enviando para nós) | [09:02] Marcos |
| FDD-EXC-02 | Aviso por e-mail ao cliente quando o webhook falha | [09:37] Larissa (próxima fase) |
| FDD-EXC-03 | Rate limiting de envio por cliente | [09:39] Larissa ("observar e decidir depois") |
| FDD-EXC-04 | Dashboard visual para o cliente | [09:40] Larissa (projeto do time de frontend) |
| FDD-EXC-05 | Arquivamento das linhas entregues (~30 dias) | [09:08] Diego |
| FDD-EXC-06 | Múltiplos workers em paralelo (partição ou lock) | [09:13] Diego |
| FDD-EXC-07 | Garantia de ordenação global e exactly-once | [09:13] Larissa, [09:25] Diego |
| FDD-EXC-08 | Itens do pedido no payload | [09:43] Diego |
| FDD-EXC-09 | Evento na criação do pedido (`OrderService.create`), que não foi discutido (RFC Q9) | [09:40] Bruno (só `changeStatus`) |

---

## 4. Fluxos detalhados

### 4.1 Criação do evento na outbox

Os passos acontecem **dentro** do `prisma.$transaction` de `changeStatus`, depois do `tx.orderStatusHistory.create` ([09:40] Bruno):

```
changeStatus(id, input, userId)
└─ prisma.$transaction(async (tx) => {
     order = tx.order.findUnique(...)               // já existe
     validações canTransition / mesma origem        // já existe
     debitStock / replenishStock                    // já existe
     tx.order.update(status = to)                   // já existe
     tx.orderStatusHistory.create(...)              // já existe
     await publishWebhookEvent(tx, order, from, to) // NOVO
     refreshed = tx.order.findUnique(...)           // já existe
   })
```

`publishWebhookEvent(tx, order, fromStatus, toStatus)`, em `src/modules/webhooks/webhook.publisher.ts` **(novo)**, é uma função que recebe o client da transação, sem injetar repository ([09:41] Bruno, [09:41] Diego). Ela faz o seguinte:

1. Busca os endpoints com `customerId = order.customerId` e `active = true`, usando o índice `(customerId, active)`.
2. Fica só com aqueles cujo `events` (lista de `OrderStatus`) contém `toStatus`. Se não sobrar nenhum, **retorna sem gravar nada** ([09:34] Bruno).
3. Gera **um** `eventId = uuidv4()` para esta mudança de status ([09:25] Diego), usando o pacote `uuid` que já está nas dependências.
4. Monta o payload **snapshot** ([09:52] Larissa) conforme o §5.7, com `timestamp = now()` em ISO 8601 e `event_type = "order.status_changed"` ([09:43] Diego).
5. Executa `tx.webhookOutbox.createMany`, gravando uma linha por endpoint interessado com `status = PENDING`, `attempts = 0` e `nextAttemptAt = now()` ([ADR-007](adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md)).
6. Não captura erro nenhum. Qualquer exceção sobe e o Prisma faz rollback da transação inteira: pedido, histórico, estoque e outbox ([09:40] Bruno).

### 4.2 Processamento pelo worker

O entry point é `src/worker.ts` **(novo)**, executado com `npm run worker` ([09:11] Larissa). A lógica fica em `src/modules/webhooks/webhook.worker.ts` **(novo)** ([09:28] Bruno).

**Inicialização**

1. `const prisma = createPrismaClient()`, de `src/config/database.ts`: mesma `DATABASE_URL`, instância própria ([09:30] Bruno).
2. **Recuperação de crash:** a linha `UPDATE webhook_outbox SET status='PENDING' WHERE status='PROCESSING'` vale porque há um único worker ([09:12] Diego). O reenvio que isso pode causar é coberto pelo at-least-once ([09:24] Diego).
3. Registra `SIGINT` e `SIGTERM` como o `src/server.ts` faz. Ao receber o sinal, termina o lote atual, chama `prisma.$disconnect()` e encerra.

**Ciclo (a cada 2 s, [09:09] Diego)**

```
loop:
  inicio = now()
  candidatos = SELECT * FROM webhook_outbox
               WHERE status = 'PENDING' AND nextAttemptAt <= now()
               ORDER BY createdAt ASC
               LIMIT WEBHOOK_BATCH_SIZE                      -- "batch pequeno" [09:08] Diego
  para cada evento em candidatos:
     se existe evento anterior do mesmo (webhookId, orderId) com status
        IN ('PENDING','PROCESSING') e createdAt menor → pular   -- (proposta) §4.3, RFC Q8
     UPDATE ... SET status='PROCESSING' WHERE id=? AND status='PENDING'
     entregar(evento)                                         -- §4.2.1
  log 'webhook_worker_cycle' {claimed, delivered, retried, deadLettered, durationMs}
  aguardar max(0, 2000 - (now() - inicio)) ms
```

- `WEBHOOK_BATCH_SIZE` é uma constante em `src/modules/webhooks/webhook.constants.ts` **(novo)**. A reunião só diz "batch pequeno" ([09:08] Diego), então o valor inicial é calibrado na implementação.
- As constantes com valor decidido na reunião (polling de 2 s, timeout de 10 s, backoff e 64 KB) ficam no mesmo arquivo e **não** são expostas por variável de ambiente. Assim, nenhuma alteração em `src/config/env.ts` é necessária.

#### 4.2.1 Entrega de um evento

1. Carrega o endpoint pelo `webhookId`. Se `active = false`, vai para a DLQ com `WEBHOOK_INACTIVE` (§4.4). Isso permite o replay depois de uma reativação _(proposta)_.
2. Serializa o payload (`JSON.stringify(outbox.payload)`). Se `Buffer.byteLength(body) > 65_536`, vai **direto** para a DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE`, sem retry ([09:23] Sofia, [09:24] Larissa).
3. Calcula a assinatura com `createHmac('sha256', secret).update(body).digest('hex')`, de `node:crypto`. Durante a carência de rotação, calcula também com `previousSecret` (§5.7, _(proposta)_).
4. Envia `fetch(url, { method: 'POST', headers, body, signal: AbortSignal.timeout(10_000) })` ([09:42] Diego). O `fetch` é nativo do Node ≥ 20, versão exigida em `package.json` (`engines`).
5. Grava uma linha em `webhook_deliveries` com: tentativa, sucesso, status HTTP, corpo da resposta (truncado), `durationMs` e `errorCode` ([09:34] Marcos).
6. Resultado:
   - **2xx:** `status = DELIVERED`, `deliveredAt = now()`.
   - **Qualquer outro caso** (não-2xx, timeout ou erro de rede): segue para o §4.3.

### 4.3 Retry com backoff

Ao falhar, `attempts = attempts + 1` ([09:15] Diego, [09:17] Diego):

| `attempts` após a falha | Próxima tentativa em | Tempo acumulado desde a 1ª falha |
|---|---|---|
| 1 | +1 min | 1 min |
| 2 | +5 min | 6 min |
| 3 | +30 min | 36 min |
| 4 | +2 h | 2 h 36 min |
| 5 | +12 h | 14 h 36 min |
| 6 | — → **DLQ** (§4.4) | — |

- Enquanto `attempts ≤ 5`: `status = PENDING`, `nextAttemptAt = now() + BACKOFF[attempts-1]` e `lastErrorCode` = código da falha.
- São **1 envio inicial + 5 retentativas** (ver RFC Q3 e [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md)).
- Toda falha conta como tentativa, seja timeout, erro de rede ou HTTP não-2xx. A reunião não distinguiu 4xx de 5xx ([09:42] Diego trata o timeout como falha com retry).
- **Ordenação com retry** _(proposta, RFC Q8)_: para manter a garantia "por `order_id`" ([09:13] Larissa), o worker **não envia** um evento enquanto houver um evento anterior do mesmo `(webhookId, orderId)` em `PENDING` ou `PROCESSING`. Eventos que já foram para a DLQ (`FAILED`) não bloqueiam os seguintes. Sem isso, um `SHIPPED` em retry poderia chegar depois de um `DELIVERED`.

### 4.4 DLQ e replay

**Envio para a DLQ** (numa única transação):

1. Atualiza a outbox: `status = FAILED`, `lastErrorCode`.
2. `INSERT webhook_dead_letter` com `outboxId`, `webhookId`, `eventId`, `payload`, `failureReason`, `lastErrorCode`, `attempts` e `failedAt` ([09:18] Diego).
3. Log `warn` `webhook_dead_lettered`.

**Replay** (`POST /api/v1/admin/webhooks/dead-letter/:id/replay`, só `ADMIN`; [09:35] Diego, [09:36] Sofia):

1. Carrega a dead letter. Se não existir, responde 404 `WEBHOOK_DEAD_LETTER_NOT_FOUND`. Se `replayedAt` já estiver preenchido, responde 409 `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`.
2. Carrega o endpoint. Se ele foi removido, responde 404 `WEBHOOK_NOT_FOUND`. Se está inativo, responde 409 `WEBHOOK_INACTIVE`.
3. Em uma transação:
   - a outbox original volta para `status = PENDING`, `attempts = 0`, `nextAttemptAt = now()`, **mantendo o `eventId`** ([09:18] Diego, "recoloca na outbox como pendente"; [ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md));
   - a dead letter recebe `replayedAt = now()` e `replayedById = req.user.id`.
4. Log `info` `webhook_dead_letter_replayed` com `{ deadLetterId, eventId, webhookId, userId }`, para auditoria ([09:36] Sofia).

### 4.5 Rotação de secret

`POST /api/v1/webhooks/:id/rotate-secret` ([09:21] Sofia) faz a rotação:

1. `previousSecret = secret`.
2. `previousSecretExpiresAt = now() + 24h`.
3. `secret = nova secret` (`randomBytes(32).toString('hex')`).
4. Devolve a nova secret **uma única vez**.

O worker assina com as duas enquanto `previousSecretExpiresAt > now()`. Depois disso, ignora a anterior e a limpa no próximo uso _(proposta)_.

Uma nova rotação durante a carência é recusada com 409 `WEBHOOK_SECRET_ROTATION_IN_PROGRESS` _(proposta)_, para nunca haver três secrets válidas.

---

## 5. Contratos públicos

Todos os endpoints exigem `Authorization: Bearer <jwt>` (`authenticate`). Os erros seguem o formato do `errorMiddleware`: `{ "error": { "code", "message", "details"? } }`.

O `customerId` vem no corpo ou na query, nunca do JWT ([09:32] Larissa). Qualquer role autenticada gerencia os endpoints ([09:37] Sofia). O replay exige `ADMIN` ([09:36] Larissa).

### 5.1 Criar webhook — `POST /api/v1/webhooks`

([09:31] Marcos)

**Request**

```http
POST /api/v1/webhooks
Authorization: Bearer eyJhbGciOi...
Content-Type: application/json

{
  "customerId": "6f1c2a7e-3b9d-4c1e-9a55-0d2f4b8e7c10",
  "url": "https://hooks.atlascomercial.com.br/oms",
  "events": ["SHIPPED", "DELIVERED"]
}
```

**Response `201 Created`.** A secret só aparece aqui e na rotação.

```json
{
  "id": "0b7f3d2c-8e41-4a6b-b1f0-2c9e7d5a4f31",
  "customerId": "6f1c2a7e-3b9d-4c1e-9a55-0d2f4b8e7c10",
  "url": "https://hooks.atlascomercial.com.br/oms",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "9f2c4e8a1b7d3f6e0a5c9b2d4f8e1a3c7b6d0e9f2a4c8e1b3d7f6a0c5e9b2d4f",
  "createdAt": "2026-12-09T13:02:11.482Z",
  "updatedAt": "2026-12-09T13:02:11.482Z"
}
```

| Status | Código | Quando |
|---|---|---|
| 201 | — | Criado |
| 400 | `VALIDATION_ERROR` | Corpo fora do schema Zod: `customerId` não-UUID, `url` malformada, `events` vazio ou com status inexistente |
| 400 | `WEBHOOK_INVALID_URL` | URL sem `https` ([09:23] Sofia) |
| 401 | `UNAUTHORIZED` | Sem token ou token inválido |
| 404 | `WEBHOOK_CUSTOMER_NOT_FOUND` | `customerId` inexistente |

### 5.2 Listar webhooks de um cliente — `GET /api/v1/webhooks?customerId=…&page=1&pageSize=20`

([09:33] Bruno)

Usa o `paginated()` de `src/shared/http/response.ts`. **Nunca** devolve a secret.

**Response `200 OK`**

```json
{
  "data": [
    {
      "id": "0b7f3d2c-8e41-4a6b-b1f0-2c9e7d5a4f31",
      "customerId": "6f1c2a7e-3b9d-4c1e-9a55-0d2f4b8e7c10",
      "url": "https://hooks.atlascomercial.com.br/oms",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "previousSecretExpiresAt": null,
      "createdAt": "2026-12-09T13:02:11.482Z",
      "updatedAt": "2026-12-09T13:02:11.482Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

| Status | Código | Quando |
|---|---|---|
| 200 | — | OK; lista vazia se não houver webhooks |
| 400 | `VALIDATION_ERROR` | `customerId` ausente ou não-UUID |
| 401 | `UNAUTHORIZED` | — |

### 5.3 Editar webhook — `PATCH /api/v1/webhooks/:id`

([09:33] Bruno)

**Request**

```json
{ "events": ["PAID", "SHIPPED", "DELIVERED"], "active": true }
```

**Response `200 OK`:** mesmo formato de item do §5.2, sem a secret.

| Status | Código | Quando |
|---|---|---|
| 200 | — | Atualizado |
| 400 | `VALIDATION_ERROR` | Corpo vazio ou fora do schema |
| 400 | `WEBHOOK_INVALID_URL` | Nova URL sem `https` |
| 404 | `WEBHOOK_NOT_FOUND` | `id` inexistente |

A mudança em `events` ou `active` vale para mudanças de status **depois** do commit da edição, porque o filtro é aplicado na inserção ([ADR-007](adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md)).

### 5.4 Remover webhook — `DELETE /api/v1/webhooks/:id`

([09:33] Bruno)

**Response `204 No Content`.**

Efeito:

- Apaga o endpoint.
- Apaga em cascata as linhas de `webhook_outbox` e `webhook_deliveries` dele.
- As linhas de `webhook_dead_letter` ficam com `webhookId = NULL`, para preservar a evidência ([09:18] Diego) _(proposta)_.

| Status | Código | Quando |
|---|---|---|
| 204 | — | Removido |
| 404 | `WEBHOOK_NOT_FOUND` | `id` inexistente |

### 5.5 Histórico de entregas — `GET /api/v1/webhooks/:id/deliveries`

([09:34] Marcos)

Devolve as **100 tentativas mais recentes**, da mais nova para a mais antiga.

**Response `200 OK`**

```json
{
  "data": [
    {
      "id": "c3e1a9d2-5f7b-4e08-8a6c-1d2b3c4e5f60",
      "eventId": "a41f0c9e-2d7b-4f3a-9c18-6b5e0d2f7a93",
      "attemptNumber": 2,
      "success": true,
      "responseStatus": 200,
      "durationMs": 184,
      "errorCode": null,
      "payload": { "event_id": "a41f0c9e-2d7b-4f3a-9c18-6b5e0d2f7a93", "event_type": "order.status_changed", "...": "..." },
      "responseBody": "{\"received\":true}",
      "createdAt": "2026-12-09T13:07:15.020Z"
    },
    {
      "id": "8b2d4f6a-1c3e-4a5b-9d7f-0e2c4a6b8d10",
      "eventId": "a41f0c9e-2d7b-4f3a-9c18-6b5e0d2f7a93",
      "attemptNumber": 1,
      "success": false,
      "responseStatus": null,
      "durationMs": 10000,
      "errorCode": "WEBHOOK_DELIVERY_TIMEOUT",
      "payload": { "...": "..." },
      "responseBody": null,
      "createdAt": "2026-12-09T13:06:05.003Z"
    }
  ]
}
```

| Status | Código | Quando |
|---|---|---|
| 200 | — | OK |
| 404 | `WEBHOOK_NOT_FOUND` | `id` inexistente |

### 5.6 Rotacionar secret — `POST /api/v1/webhooks/:id/rotate-secret`

([09:21] Sofia)

**Request:** corpo vazio.

**Response `200 OK`**

```json
{
  "id": "0b7f3d2c-8e41-4a6b-b1f0-2c9e7d5a4f31",
  "secret": "1d4b7e0a3c6f9b2e5a8d1c4f7b0e3a6d9c2f5b8e1a4d7c0f3b6e9a2d5c8f1b4e",
  "previousSecretExpiresAt": "2026-12-10T14:20:00.000Z"
}
```

| Status | Código | Quando |
|---|---|---|
| 200 | — | Rotacionada; a anterior vale por mais 24 h ([09:21] Sofia) |
| 404 | `WEBHOOK_NOT_FOUND` | `id` inexistente |
| 409 | `WEBHOOK_SECRET_ROTATION_IN_PROGRESS` | Já existe uma secret anterior em carência _(proposta)_ |

### 5.7 Requisição enviada ao cliente (outbound)

Este é o contrato que o **cliente** implementa ([09:43] Diego, [09:44] Diego, [09:44] Sofia).

```http
POST https://hooks.atlascomercial.com.br/oms
Content-Type: application/json
X-Event-Id: a41f0c9e-2d7b-4f3a-9c18-6b5e0d2f7a93
X-Webhook-Id: 0b7f3d2c-8e41-4a6b-b1f0-2c9e7d5a4f31
X-Timestamp: 2026-12-09T13:06:05.001Z
X-Signature: sha256=5d41402abc4b2a76b9719d911017c592ae0c7e3b8f1f2b6f0d6c9e5a1b3c7d2e

{
  "event_id": "a41f0c9e-2d7b-4f3a-9c18-6b5e0d2f7a93",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-09T13:06:03.512Z",
  "order_id": "e2b7c4d1-9f3a-4e6b-8c2d-5a1f0e9b7c36",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "6f1c2a7e-3b9d-4c1e-9a55-0d2f4b8e7c10",
  "total_cents": 158900
}
```

| Header | Conteúdo | Origem |
|---|---|---|
| `X-Event-Id` | UUID do evento. É o mesmo em todas as tentativas e no replay. O cliente deduplica por ele. | [09:25] Diego |
| `X-Signature` | `sha256=<hex>`: HMAC-SHA256 do **corpo bruto** com a secret do endpoint. Na carência, `sha256=<nova>,sha256=<anterior>` _(proposta, RFC Q4)_. | [09:20] Sofia, [09:22] Sofia |
| `X-Timestamp` | Momento do envio (ISO 8601), para o cliente detectar replay attack. Não entra na assinatura (RFC Q5). | [09:44] Diego |
| `X-Webhook-Id` | `id` do endpoint cadastrado | [09:44] Sofia |
| `Content-Type` | `application/json` | [09:44] Diego |

Notas sobre o payload:

- `timestamp` no payload é o momento da mudança de status (snapshot). `X-Timestamp` é o momento do envio.
- Os nomes de campo do payload estão em `snake_case`, como listado na reunião ([09:43] Diego). Os endpoints de gestão seguem o `camelCase` usado no resto da API.

**Respostas esperadas do cliente**

- Qualquer **2xx** dentro de 10 s conta como entregue.
- Qualquer outra coisa conta como falha e entra no retry (§4.3).

### 5.8 Replay da DLQ — `POST /api/v1/admin/webhooks/dead-letter/:id/replay`

([09:18] Diego, [09:36] Sofia)

**Request:** corpo vazio. Exige `role = ADMIN`.

**Response `202 Accepted`**

```json
{
  "deadLetterId": "7e9c1b3d-5a2f-4c6e-8b0d-2f4a6c8e0b13",
  "outboxId": "4c6e8a0b-2d4f-4a6c-9e1b-3d5f7a9c1e24",
  "eventId": "a41f0c9e-2d7b-4f3a-9c18-6b5e0d2f7a93",
  "status": "PENDING",
  "replayedAt": "2026-12-10T09:15:42.118Z",
  "replayedById": "1a2b3c4d-5e6f-4a7b-8c9d-0e1f2a3b4c5d"
}
```

| Status | Código | Quando |
|---|---|---|
| 202 | — | Evento recolocado na outbox; o worker envia no próximo ciclo |
| 401 | `UNAUTHORIZED` | — |
| 403 | `FORBIDDEN` | Usuário sem role `ADMIN` (`requireRole`) |
| 404 | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | Dead letter inexistente |
| 404 | `WEBHOOK_NOT_FOUND` | O endpoint do evento foi removido |
| 409 | `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | O replay já foi feito |
| 409 | `WEBHOOK_INACTIVE` | O endpoint está desativado |

---

## 6. Matriz de erros

As classes ficam em `src/modules/webhooks/webhook.errors.ts` **(novo)** e estendem as classes de `src/shared/errors/http-errors.ts` ([09:28] Bruno, [09:29] Larissa).

| Código | HTTP | Classe base | Origem do erro | Quando ocorre | Retry? |
|---|---|---|---|---|---|
| `WEBHOOK_NOT_FOUND` | 404 | `AppError` (404) | API | Endpoint inexistente (§5.3–5.6, §5.8) | — |
| `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | `AppError` (404) | API | `customerId` inexistente na criação | — |
| `WEBHOOK_INVALID_URL` | 400 | `BadRequestError` | API | URL não-`https` ([09:23] Sofia) | — |
| `WEBHOOK_SECRET_ROTATION_IN_PROGRESS` | 409 | `ConflictError` | API | Rotação durante a carência _(proposta)_ | — |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | `AppError` (404) | API admin | Dead letter inexistente | — |
| `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | `ConflictError` | API admin | Replay repetido | — |
| `WEBHOOK_INACTIVE` | 409 / — | `ConflictError` | API admin / worker | Replay para endpoint inativo; no worker, envia para a DLQ | Não (DLQ) |
| `WEBHOOK_SECRET_REQUIRED` | — | `AppError` | Worker | Endpoint sem secret no envio. É uma violação de invariante: a secret é gerada sempre ([09:28] Bruno cita o código; [09:31] Marcos) | Não (DLQ) |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | — | `AppError` | Worker | Corpo > 64 KB ([09:24] Larissa) | Não (DLQ) |
| `WEBHOOK_DELIVERY_TIMEOUT` | — | — (gravado em `errorCode`) | Worker | Sem resposta em 10 s ([09:42] Diego) | Sim |
| `WEBHOOK_DELIVERY_HTTP_ERROR` | — | — | Worker | Resposta não-2xx | Sim |
| `WEBHOOK_DELIVERY_NETWORK_ERROR` | — | — | Worker | DNS, conexão recusada ou erro de TLS | Sim |
| `WEBHOOK_MAX_ATTEMPTS_EXCEEDED` | — | — | Worker | 6ª falha; vai para a DLQ ([09:17] Larissa) | Não (DLQ) |

**Por que `WEBHOOK_INVALID_URL` não fica só no Zod.** O `validate()` de `src/middlewares/validate.middleware.ts` converte qualquer `ZodError` em `ValidationError`, que sai como `VALIDATION_ERROR`. Para o cliente receber o código específico pedido em [09:28] (Bruno), a divisão fica assim:

- o schema Zod valida o **formato** (`z.string().url()`);
- o `WebhookService` valida o **protocolo** `https` e lança `WebhookInvalidUrlError`.

A validação continua sendo "uma validação de entrada" ([09:23] Sofia); só muda a camada que a executa.

**Erros do `changeStatus`:** qualquer falha em `publishWebhookEvent` sobe sem tratamento. Se for um erro do Prisma, o `errorMiddleware` responde 500 `INTERNAL_SERVER_ERROR` e registra o log, como já faz hoje. O status **não** muda ([09:40] Bruno).

## 7. Estratégias de resiliência

| Estratégia | Valor | Origem |
|---|---|---|
| Timeout por chamada | 10 s (`AbortSignal.timeout`) | [09:42] Diego |
| Retries | 5 retentativas após o envio inicial | [09:15] Diego, [09:17] Larissa |
| Backoff | 1m, 5m, 30m, 2h, 12h (fixo, sem jitter) | [09:17] Diego |
| Fallback | DLQ em `webhook_dead_letter` com replay manual por um ADMIN | [09:18] Diego |
| Isolamento | Um cliente lento só consome o próprio timeout; a API não é afetada (processo separado) | [09:04] Bruno, [09:11] Diego |
| Recuperação de crash | `PROCESSING` → `PENDING` na inicialização | Consequência do at-least-once ([09:24] Diego) |
| Proteção do envio | Payload > 64 KB não é enviado | [09:24] Larissa |
| Encerramento gracioso | Termina o lote e chama `prisma.$disconnect()`, como em `src/server.ts` | `src/server.ts` |

Limitação conhecida: um único worker processa os eventos em série. Por isso, vários clientes respondendo no limite de 10 s atrasam o lote ([09:12] Diego, single-worker). A idade do evento pendente mais antigo é monitorada (§8). A saída é a questão Q2 do RFC.

## 8. Observabilidade

O projeto não tem biblioteca de métricas nem de tracing. O único instrumento é o Pino (`src/shared/logger/index.ts`), e nada novo será adicionado ([09:29] Bruno).

### Logs (Pino, JSON estruturado)

| Evento (`msg`) | Nível | Campos | Processo |
|---|---|---|---|
| `webhook_event_enqueued` | info | `eventId`, `orderId`, `webhookIds[]`, `toStatus` | API |
| `webhook_worker_started` / `webhook_worker_stopped` | info | `pid`, `signal` | Worker |
| `webhook_worker_cycle` | debug (info se `claimed > 0`) | `claimed`, `delivered`, `retried`, `deadLettered`, `durationMs` | Worker |
| `webhook_delivery_succeeded` | info | `eventId`, `outboxId`, `webhookId`, `attempt`, `statusCode`, `durationMs` | Worker |
| `webhook_delivery_failed` | warn | os mesmos campos + `errorCode`, `nextAttemptAt` | Worker |
| `webhook_dead_lettered` | warn | `eventId`, `webhookId`, `lastErrorCode`, `attempts` | Worker |
| `webhook_dead_letter_replayed` | info | `deadLetterId`, `eventId`, `webhookId`, `userId` (auditoria, [09:36] Sofia) | API |
| `webhook_secret_rotated` | info | `webhookId`, `userId` (**sem** a secret) | API |

**Redação de dados sensíveis:** acrescentar `'*.secret'` e `'*.previousSecret'` ao `redactPaths` de `src/shared/logger/index.ts`. Já houve secret vazada em log ([09:22] Diego).

### Métricas

Sem biblioteca de métricas, elas são derivadas dos logs acima ou de consultas SQL periódicas.

| Métrica | Como obter | Uso |
|---|---|---|
| `webhook_delivery_latency_ms` (commit → entrega) | `deliveredAt - createdAt` da outbox | Verificar a meta de < 10 s ([09:02] Marcos) |
| `webhook_deliveries_total{result}` | Contagem de `webhook_delivery_succeeded` e `webhook_delivery_failed` | Taxa de sucesso |
| `webhook_outbox_pending` e `webhook_outbox_oldest_pending_age_s` | `SELECT COUNT(*), MIN(createdAt) ... WHERE status='PENDING' AND nextAttemptAt<=now()` | Alerta de worker parado ou atrasado |
| `webhook_dead_letter_total` | Contagem de `webhook_dead_letter` com `replayedAt IS NULL` | Atenção operacional |
| `webhook_sends_per_webhook_per_minute` | Agregação de `webhook_delivery_*` por `webhookId` | Subsídio para a decisão de rate limiting (RFC Q1, [09:39] Larissa) |

### Tracing

Não há tracing distribuído no projeto, e adicioná-lo está fora do escopo. A correlação é feita por IDs:

- `eventId`, `outboxId`, `webhookId` e `orderId` aparecem em **todos** os logs do worker;
- o cliente recebe o mesmo `eventId` no `X-Event-Id`, o que permite cruzar com os logs dele;
- o log `webhook_event_enqueued` sai na API, na mesma requisição que já tem `requestId` (`src/middlewares/request-logger.middleware.ts`). Com isso, a requisição `PATCH /orders/:id/status` fica ligada ao `eventId`.

## 9. Dependências e compatibilidade

| Item | Situação |
|---|---|
| MySQL 8 (`docker-compose.yml`) e Prisma 5.22 (`package.json`) | Existentes. Novas tabelas via `prisma migrate dev`, numa nova pasta em `prisma/migrations/` |
| Pino 9.5 | Existente |
| `uuid` 11 | Existente; gera o `event_id` |
| `node:crypto` (HMAC, `randomBytes`) e `fetch` + `AbortSignal.timeout` | Nativos do Node ≥ 20 (`engines` em `package.json`) |
| Novo processo | `npm run worker`. Em produção, `node --env-file=.env dist/worker.js`, compilado pelo `tsc -p tsconfig.build.json` já existente |
| Compatibilidade da API | Só adições. `PATCH /api/v1/orders/:id/status` mantém request e response |
| Clientes | Precisam de um endpoint `https`, verificar o HMAC e deduplicar pelo `X-Event-Id` (portal do desenvolvedor, [09:26] Marcos) |
| Revisão de segurança | Bloqueia o deploy: pelo menos 2 dias úteis com a Sofia ([09:46] Sofia) |

## 10. Critérios de aceite técnicos

| ID | Critério |
|---|---|
| FDD-CA-01 | `PATCH /api/v1/orders/:id/status` para um status assinado por um webhook ativo cria exatamente 1 linha `PENDING` em `webhook_outbox` por webhook interessado, todas com o mesmo `eventId`. |
| FDD-CA-02 | Se nenhum webhook do cliente assina o `toStatus`, nenhuma linha é criada. |
| FDD-CA-03 | Se `changeStatus` falha (ex.: `InsufficientStockError` em `PENDING→PAID`), nenhuma linha é criada na outbox. Se a inserção na outbox falha, o status do pedido não muda. |
| FDD-CA-04 | Com o worker rodando e o cliente respondendo 200, o evento sai em até 10 s após o commit e fica `DELIVERED`. |
| FDD-CA-05 | O cliente consegue recomputar o `X-Signature` com HMAC-SHA256 do corpo bruto e da secret devolvida na criação. |
| FDD-CA-06 | Com o cliente respondendo 500, as tentativas seguem a progressão do §4.3. Após a 6ª falha, existe a linha em `webhook_dead_letter` e a outbox fica `FAILED`. |
| FDD-CA-07 | O replay por um ADMIN devolve 202, recoloca o evento em `PENDING` com o **mesmo** `eventId` e grava `replayedById`. Por um OPERATOR, devolve 403. |
| FDD-CA-08 | Criar um webhook com `http://` devolve 400 `WEBHOOK_INVALID_URL`. |
| FDD-CA-09 | Depois da rotação, as entregas nas 24 h seguintes são verificáveis com a secret nova e com a anterior. Depois disso, só com a nova. |
| FDD-CA-10 | `GET /api/v1/webhooks/:id/deliveries` devolve no máximo 100 itens, com sucesso ou falha, payload, resposta e duração. |
| FDD-CA-11 | Nenhum log contém o valor de `secret` ou `previousSecret`. |
| FDD-CA-12 | Matar o worker durante um envio e reiniciá-lo leva à reentrega, com o mesmo `X-Event-Id`. |

## 11. Integração com o sistema existente

### 11.1 Arquivos existentes que mudam

| Arquivo | Integração |
|---|---|
| `src/modules/orders/order.service.ts` | Em `changeStatus`, chamar `await publishWebhookEvent(tx, order, from, to)` logo depois de `tx.orderStatusHistory.create` e **dentro** do mesmo `prisma.$transaction` ([09:40] Bruno). O `order` já é carregado no início da transação. Faltam `orderNumber`, `customerId` e `totalCents`, que já estão no registro. O construtor `OrderService(orders, prisma)` **não muda**, porque a função recebe o `tx` ([09:41] Diego). `create` não é alterado (RFC Q9). |
| `prisma/schema.prisma` | Novos modelos `WebhookEndpoint` (`@@map("webhook_endpoints")`), `WebhookOutbox` (`webhook_outbox`), `WebhookDelivery` (`webhook_deliveries`) e `WebhookDeadLetter` (`webhook_dead_letter`), e o enum `WebhookOutboxStatus { PENDING PROCESSING DELIVERED FAILED }` ([09:08] Diego). Chaves `String @id @default(uuid()) @db.Char(36)`, como em todos os modelos ([09:51] Larissa). Nova relação `webhooks WebhookEndpoint[]` em `Customer`. Detalhes no §11.3. |
| `src/shared/errors/http-errors.ts` / `src/shared/errors/index.ts` | Sem alteração obrigatória. As classes `WEBHOOK_*` estendem `BadRequestError`, `ConflictError` e `AppError` no novo `webhook.errors.ts`, como `InvalidStatusTransitionError` estende `ConflictError` ([09:28] Bruno). |
| `src/middlewares/error.middleware.ts` | **Sem alteração.** Os erros novos são `AppError` e saem como `{ error: { code, message, details } }` ([09:29] Bruno). |
| `src/middlewares/auth.middleware.ts` | Reuso de `authenticate` em todas as rotas e de `requireRole('ADMIN')` no replay ([09:36] Larissa). Sem alteração. |
| `src/middlewares/validate.middleware.ts` | Reuso de `validate({ body, params, query })` com os novos schemas. Sem alteração; ver a nota sobre `WEBHOOK_INVALID_URL` no §6. |
| `src/shared/logger/index.ts` | Acrescentar `'*.secret'` e `'*.previousSecret'` a `redactPaths`. É a **única** alteração na infraestrutura compartilhada. |
| `src/shared/http/response.ts` | Reuso de `paginated()` na listagem (§5.2). |
| `src/config/database.ts` | Reuso de `createPrismaClient()` no worker (instância própria; [09:30] Bruno). |
| `src/app.ts` | Em `buildControllers`: `new WebhookRepository(prisma)`, `new WebhookService(...)`, `new WebhookController(...)` e `new WebhookAdminController(...)`. Os dois controllers são devolvidos em `Controllers`. |
| `src/routes/index.ts` | Adicionar `webhooks` e `webhooksAdmin` ao tipo `Controllers`. Montar `router.use('/webhooks', buildWebhookRouter(...))` e `router.use('/admin/webhooks', buildWebhookAdminRouter(...))`. |
| `src/server.ts` | Não muda. É o **modelo** para `src/worker.ts` **(novo)**: bootstrap, `logger.fatal` em `bootstrap_failed` e shutdown por `SIGINT`/`SIGTERM` com `prisma.$disconnect()`. |
| `src/modules/orders/order.schemas.ts` | Não muda. Serve de modelo para validar `events` com `z.array(z.nativeEnum(OrderStatus)).min(1)`, como `updateOrderStatusSchema` faz com `toStatus`. |
| `package.json` | Novos scripts: `"worker": "tsx watch --env-file=.env src/worker.ts"` (espelha `dev`) e `"start:worker": "node --env-file=.env dist/worker.js"` (espelha `start`) ([09:11] Larissa). |
| `tests/setup.ts` | No `beforeEach`, apagar `webhookDelivery`, `webhookDeadLetter`, `webhookOutbox` e `webhookEndpoint` **antes** de `order` e `customer`, por causa das FKs. |
| `tests/helpers/factories.ts` | Nova factory para criar um `WebhookEndpoint` de teste. |

### 11.2 Arquivos novos

| Arquivo **(novo)** | Responsabilidade |
|---|---|
| `src/worker.ts` **(novo)** | Entry point do worker ([09:11] Larissa, [09:28] Bruno) |
| `src/modules/webhooks/webhook.routes.ts` **(novo)** | `buildWebhookRouter` e `buildWebhookAdminRouter` |
| `src/modules/webhooks/webhook.controller.ts` **(novo)** | Handlers no padrão `RequestHandler` com `try/next(err)` de `order.controller.ts` |
| `src/modules/webhooks/webhook.service.ts` **(novo)** | CRUD, regra `https`, rotação, histórico e replay |
| `src/modules/webhooks/webhook.repository.ts` **(novo)** | Acesso Prisma às quatro tabelas |
| `src/modules/webhooks/webhook.schemas.ts` **(novo)** | Schemas Zod de body, params e query |
| `src/modules/webhooks/webhook.publisher.ts` **(novo)** | `publishWebhookEvent(tx, order, fromStatus, toStatus)` ([09:41] Bruno) |
| `src/modules/webhooks/webhook.worker.ts` **(novo)** | Loop, entrega, retry e DLQ ([09:28] Bruno) |
| `src/modules/webhooks/webhook.signature.ts` **(novo)** | HMAC-SHA256 e geração de secret |
| `src/modules/webhooks/webhook.errors.ts` **(novo)** | Classes `WEBHOOK_*` |
| `src/modules/webhooks/webhook.constants.ts` **(novo)** | Polling 2 s, timeout 10 s, backoff, 64 KB, tamanho do lote, limite de 100 no histórico |
| `tests/webhooks.test.ts` **(novo)** | Testes de integração (§10) |

### 11.3 Modelo de dados (proposta de `prisma/schema.prisma`)

```prisma
enum WebhookOutboxStatus {
  PENDING
  PROCESSING
  DELIVERED
  FAILED
}

model WebhookEndpoint {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(2048)
  secret                  String    @db.VarChar(128)
  previousSecret          String?   @db.VarChar(128)
  previousSecretExpiresAt DateTime?
  events                  Json      // OrderStatus[]
  active                  Boolean   @default(true)
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer   Customer          @relation(fields: [customerId], references: [id])
  outbox     WebhookOutbox[]
  deliveries WebhookDelivery[]

  @@index([customerId, active])
  @@map("webhook_endpoints")
}

model WebhookOutbox {
  id            String              @id @default(uuid()) @db.Char(36)
  eventId       String              @db.Char(36)
  webhookId     String              @db.Char(36)
  orderId       String              @db.Char(36)   // sem FK: o snapshot sobrevive ao pedido
  eventType     String              @db.VarChar(64)
  payload       Json
  status        WebhookOutboxStatus @default(PENDING)
  attempts      Int                 @default(0)
  nextAttemptAt DateTime            @default(now())
  lastErrorCode String?             @db.VarChar(64)
  deliveredAt   DateTime?
  createdAt     DateTime            @default(now())
  updatedAt     DateTime            @updatedAt

  webhook WebhookEndpoint @relation(fields: [webhookId], references: [id], onDelete: Cascade)

  @@unique([eventId, webhookId])
  @@index([status, nextAttemptAt])
  @@index([createdAt])
  @@index([webhookId, orderId, createdAt])
  @@map("webhook_outbox")
}

model WebhookDelivery {
  id             String   @id @default(uuid()) @db.Char(36)
  outboxId       String   @db.Char(36)
  webhookId      String   @db.Char(36)
  eventId        String   @db.Char(36)
  attemptNumber  Int
  success        Boolean
  responseStatus Int?
  responseBody   String?  @db.Text
  durationMs     Int
  errorCode      String?  @db.VarChar(64)
  createdAt      DateTime @default(now())

  webhook WebhookEndpoint @relation(fields: [webhookId], references: [id], onDelete: Cascade)

  @@index([webhookId, createdAt])
  @@map("webhook_deliveries")
}

model WebhookDeadLetter {
  id            String    @id @default(uuid()) @db.Char(36)
  outboxId      String    @unique @db.Char(36)
  webhookId     String?   @db.Char(36)
  eventId       String    @db.Char(36)
  payload       Json
  failureReason String    @db.VarChar(500)
  lastErrorCode String    @db.VarChar(64)
  attempts      Int
  failedAt      DateTime  @default(now())
  replayedAt    DateTime?
  replayedById  String?   @db.Char(36)

  @@index([failedAt])
  @@map("webhook_dead_letter")
}
```

Notas sobre o modelo:

- **Índices da outbox.** O índice `(status, nextAttemptAt)` estende o "índice em status" de [09:08] (Diego): o worker precisa filtrar também os eventos cujo backoff já venceu. O índice `createdAt` é o de [09:08], e `(webhookId, orderId, createdAt)` atende a regra de ordenação do §4.3.
- **Payload do histórico.** `WebhookDelivery` não duplica o payload. O `GET /deliveries` junta com `webhook_outbox` pelo `outboxId`.
- **Retenção.** Arquivamento e expurgo das quatro tabelas ficam fora do escopo (FDD-EXC-05).

## 12. Riscos e mitigação

| Risco | Prob. | Impacto | Mitigação |
|---|---|---|---|
| `changeStatus` fica mais lento ou com mais lock por causa da inserção na outbox | Média | Alto | Uma única leitura indexada `(customerId, active)` e um único `createMany`. Comparar a duração do `PATCH /orders/:id/status` antes e depois nos testes. |
| Head-of-line: um evento em retry de 12 h segura os eventos seguintes do mesmo pedido | Média | Médio | Bloqueio limitado ao par `(webhookId, orderId)`. O evento vai para a DLQ depois de ~15 h e libera a fila. A regra está pendente de validação (RFC Q8). |
| Worker parado sem alarme | Baixa | Alto | Alerta sobre `webhook_outbox_oldest_pending_age_s` (§8) e logs de start e stop. |
| Um cliente lento (10 s por chamada) atrasa todos os outros (single-worker) | Média | Médio | Lote pequeno e métrica de duração do ciclo. A escala está adiada (RFC Q2). |
| Secret em texto recuperável no banco | Média | Alto | Secret por endpoint, rotação, `redact` no logger e pauta da revisão de segurança (RFC Q6, [09:46] Sofia). |
| Endpoint do cliente responde 2xx sem processar, ou processa duas vezes | Média | Médio | Documentação do at-least-once e do `X-Event-Id` no portal ([09:26] Marcos). Histórico de entregas para suporte. |
| Crescimento das tabelas sem rotina de arquivamento | Alta | Baixo (curto prazo) | Índice em `createdAt` já preparado. O arquivamento será uma feature posterior ([09:08] Diego). |
