# RFC-001 — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Autor** | Yuri Bertoldi, a partir da reunião técnica conduzida por Larissa |
| **Status** | Em revisão |
| **Data** | 2026-12-09 |
| **Revisores** | Larissa (Tech Lead), Marcos (PM), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Segurança) |
| **Documentos relacionados** | [PRD](PRD.md) · [FDD](FDD.md) · [ADRs](adrs/) · [Tracker](TRACKER.md) |

## 1. Resumo (TL;DR)

Propomos notificar clientes B2B por **webhooks outbound** sempre que o status de um pedido mudar.

- **Registro do evento:** é gravado numa tabela **outbox no MySQL existente**, na mesma transação de `OrderService.changeStatus`.
- **Envio:** um **worker em processo separado** lê a outbox **a cada 2 s** e entrega o evento ao cliente.
- **Segurança:** cada requisição é assinada com **HMAC-SHA256**, com uma secret por endpoint.
- **Garantia:** a entrega é **at-least-once**, e o cliente deduplica pelo **`X-Event-Id`**.
- **Falhas:** há **5 retentativas com backoff de 1m, 5m, 30m, 2h e 12h**. Depois disso, o evento vai para uma **DLQ** que pode ser reprocessada por um ADMIN.
- **Infraestrutura:** nada novo. O módulo segue os padrões do projeto.

## 2. Contexto e problema

Atlas Comercial, MaxDistribuição e Nova Cargo pediram formalmente para ser avisados quando o status dos pedidos muda. Hoje eles fazem polling no `GET /orders`, o que deixa a integração lenta e cara. A Atlas ameaça migrar para um concorrente se a solução não sair até o fim do trimestre ([09:00] Marcos). Para eles, menos de 10 s já é "tempo real" ([09:02] Marcos). Eles só querem receber eventos, não enviar ([09:02] Marcos).

O sistema não tem hoje nenhum mecanismo de evento, fila ou notificação externa. A mudança de status é uma transação que já é pesada: atualiza o pedido, grava o histórico e mexe no estoque (`src/modules/orders/order.service.ts`, [09:04] Bruno). Ela não pode ficar esperando uma chamada HTTP para um cliente externo, e também não pode perder o evento se o cliente estiver fora do ar ([09:04] Bruno).

## 3. Proposta técnica

```
 PATCH /orders/:id/status                         Worker (processo separado)
 ┌──────────────────────────────┐                ┌───────────────────────────────┐
 │ prisma.$transaction          │                │ a cada 2s: lê PENDING antigos │
 │  1. update orders            │   webhook_     │ assina HMAC-SHA256            │
 │  2. insert status_history    │──► outbox ────►│ POST https (timeout 10s)      │──► Cliente
 │  3. débito/reposição estoque │   (MySQL)      │ 2xx → DELIVERED               │
 │  4. publishWebhookEvent(tx)  │                │ falha → retry com backoff     │
 └──────────────────────────────┘                │ esgotou → webhook_dead_letter │
                                                 └───────────────────────────────┘
```

A proposta tem cinco componentes:

1. **Publicação transacional.** `changeStatus` chama `publishWebhookEvent(tx, order, fromStatus, toStatus)`, que recebe o client da transação atual ([09:41] Bruno). A função seleciona os webhooks ativos do cliente cujo filtro inclui o novo status. Para cada um, grava na outbox um **snapshot** do payload. Se essa gravação falhar, a mudança de status inteira faz rollback. Ver [ADR-001](adrs/ADR-001-outbox-no-mysql.md) e [ADR-007](adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md).
2. **Entrega assíncrona.** Um worker único roda como processo separado (`src/worker.ts` **(novo)**, `npm run worker`) e faz polling de 2 s, processando em ordem de criação. Ver [ADR-002](adrs/ADR-002-worker-separado-em-polling.md).
3. **Confiabilidade.**
   - Cada chamada tem timeout de 10 s.
   - Há retry com backoff fixo e DLQ em tabela própria.
   - O replay é manual, feito por um ADMIN e auditado.
   - A entrega é at-least-once com `X-Event-Id`.

   Ver [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) e [ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md).
4. **Segurança.**
   - Assinatura HMAC-SHA256 do corpo.
   - Uma secret por endpoint, gerada pela plataforma e rotacionável com carência de 24 h.
   - Só URLs `https` são aceitas.
   - Cada payload tem no máximo 64 KB.

   Ver [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md).
5. **API de gestão.** Ficam no módulo `src/modules/webhooks/` **(novo)**, no padrão dos demais ([ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)):
   - CRUD de configuração de webhooks;
   - rotação de secret;
   - histórico de entregas;
   - replay da DLQ.

   Os contratos estão no [FDD §5](FDD.md#5-contratos-públicos).

## 4. Alternativas consideradas

| # | Alternativa | Trade-off que levou ao descarte |
|---|---|---|
| ALT-1 | **Disparo HTTP síncrono em `changeStatus`** | Acopla a disponibilidade e a latência do cliente à transação de status. Um cliente lento trava outros pedidos, e uma falha do cliente não tem rollback possível ([09:04] Bruno, [09:06] Diego). |
| ALT-2 | **Redis Streams / Redis Cluster como fila** | Daria reatividade e escala, mas exige infraestrutura nova para um time pequeno: overengineering ([09:07] Larissa, [09:07] Diego). |
| ALT-3 | **Trigger do MySQL para acordar o worker** | O MySQL não tem `LISTEN/NOTIFY`, e a trigger só executa SQL. Notificar o processo exigiria improviso ([09:09] Diego). |
| ALT-4 | **Retry indefinido ou só 3 tentativas** | Indefinido deixa evento pendurado para sempre. Três tentativas morrem em cerca de 30 min e não cobrem manutenções de 2 h ([09:15] Diego, [09:16] Diego). |
| ALT-5 | **Exactly-once** | Exige coordenação dos dois lados, com complexidade muito maior. O at-least-once com `event_id` é o padrão de mercado ([09:25] Diego). |
| ALT-6 | **Secret global da plataforma** | Se vazar uma, vaza tudo ([09:21] Sofia). |
| ALT-7 | **Renderizar o payload no envio** | O evento deixaria de refletir o estado no momento da mudança ([09:52] Larissa). |

## 5. Questões em aberto

| # | Questão | Origem | Encaminhamento proposto |
|---|---|---|---|
| Q1 | **Rate limiting de saída:** 50 pedidos mudando em 1 minuto geram 50 chamadas ao mesmo cliente. | [09:38] Diego; [09:39] Larissa: "observar e decidir depois" | Fora do escopo inicial. Monitorar o volume de envios por webhook ([FDD §8](FDD.md#8-observabilidade)) e decidir depois. |
| Q2 | **Escalar para mais de um worker** perde a garantia de ordenação. | [09:12] Diego; [09:13] Diego | Adiado. As opções citadas foram particionar por `order_id` ou usar lock pessimista. |
| Q3 | **Contagem de tentativas:** "5 tentativas" com 5 intervalos significa 5 envios ou 6? | [09:17] Diego; [09:48] Larissa | O pacote adota 1 envio inicial + 5 retentativas, a única leitura compatível com "quase 15 h". Larissa precisa confirmar. |
| Q4 | **Assinatura durante a carência de 24 h:** se a secret antiga "fica válida em paralelo", qual assinatura enviamos? | [09:21] Sofia | Proposta no FDD: enviar as duas assinaturas no `X-Signature`. Depende da revisão da Sofia. |
| Q5 | **`X-Timestamp` fora da assinatura:** a assinatura cobre só o corpo, então o timestamp pode ser alterado no caminho. Isso enfraquece a detecção de replay. | [09:22] Sofia; [09:44] Diego | Avaliar na revisão de segurança se o timestamp deve entrar no conteúdo assinado. |
| Q6 | **Armazenamento da secret:** ela precisa ser recuperável para assinar (não dá para guardar só um hash). Precisa ser cifrada em repouso? | [09:46] Sofia ("HMAC e geração de secret eu quero olhar com calma") | Pauta da revisão de segurança antes do deploy. |
| Q7 | **Endurecer as permissões do CRUD.** Hoje qualquer role autenticada gerencia qualquer webhook, e não há vínculo entre usuário e cliente no modelo `User`. | [09:37] Sofia; [09:32] Marcos | Começar com qualquer role autenticada; endurecer numa fase futura. |
| Q8 | **Ordenação com retry:** com um evento do pedido X esperando retry, o próximo evento de X é enviado antes? | [09:12] Diego; [09:13] Larissa (garantia por `order_id`) | Proposta no FDD: segurar os eventos seguintes do mesmo pedido e endpoint até o anterior sair (§4.3). Bruno e Diego precisam validar. |
| Q9 | **Criação do pedido** (`PENDING` inicial em `OrderService.create`) gera evento? A reunião só tratou de `changeStatus`. | [09:40] Bruno | Fora do escopo até o PM decidir. |

## 6. Impacto e riscos

**Impacto no sistema atual**

- `changeStatus` passa a gravar até N linhas a mais na transação (N = webhooks interessados).
- Quatro tabelas novas no MySQL.
- Um novo processo (worker) para implantar e monitorar.
- Novas rotas em `/api/v1/webhooks` e `/api/v1/admin/webhooks`.
- Nenhuma mudança de contrato nos endpoints existentes.

**Cronograma:** três sprints, já com a revisão de segurança no final ([09:46] Larissa). O prazo da Atlas é o fim de novembro ([09:45] Marcos).

| Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|
| Transação de status mais lenta ou com mais contenção | Média | Alto | Filtro na inserção (só grava para webhooks interessados) e `createMany` numa única operação. Medir a duração de `changeStatus` antes e depois. |
| Cliente não deduplica e processa o evento duas vezes | Média | Médio | Destaque no portal do desenvolvedor ([09:26] Marcos), com `X-Event-Id` estável inclusive no replay. |
| Worker parado sem ninguém perceber, com eventos acumulando | Baixa | Alto | Alerta sobre a idade do evento pendente mais antigo ([FDD §8](FDD.md#8-observabilidade)). |
| Vazamento de secret (pelo cliente ou pelo nosso banco) | Média | Alto | Secret por endpoint, rotação com carência e `redact` no logger. Q6 vai para a revisão de segurança. |
| Prazo apertado em três sprints | Média | Alto | Escopo enxuto: sem e-mail, sem dashboard, sem rate limiting ([09:48] Larissa). |

## 7. Decisões relacionadas

- [ADR-001 — Padrão Outbox no MySQL existente](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002 — Worker em processo separado, por polling de 2 s](adrs/ADR-002-worker-separado-em-polling.md)
- [ADR-003 — Retry com backoff exponencial fixo e DLQ em tabela separada](adrs/ADR-003-retry-com-backoff-e-dlq.md)
- [ADR-004 — HMAC-SHA256 com secret por endpoint e rotação com carência de 24 h](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005 — At-least-once com `X-Event-Id`](adrs/ADR-005-at-least-once-com-x-event-id.md)
- [ADR-006 — Reuso dos padrões existentes do projeto](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
- [ADR-007 — Payload snapshot e filtro de eventos na inserção](adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md)
