# Tracker de Rastreabilidade

Este tracker liga cada item dos documentos à sua origem: uma fala da transcrição (`[hh:mm] Nome`) ou um arquivo do código. Quando um item tem várias origens, a tabela mostra a principal; as demais aparecem no próprio documento.

Os itens marcados como _(proposta)_ no FDD não foram fechados na reunião. Eles aparecem aqui ligados à fala que os motiva e também como questão em aberto no RFC.

**Legenda de IDs**

| Prefixo | Significado |
|---|---|
| `PRD-*` | [PRD](PRD.md) |
| `RFC-*` | [RFC](RFC.md) |
| `FDD-*` | [FDD](FDD.md) |
| `ADR-NNN` / `ADR-NNN-ALT-n` | Decisão e alternativas de cada [ADR](adrs/) |

## PRD

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-CTX-01 | docs/PRD.md | Contexto | Três clientes B2B pediram notificação de mudança de status | TRANSCRICAO | [09:00] Marcos |
| PRD-CTX-02 | docs/PRD.md | Contexto | Máquina de estados do pedido sem nenhuma notificação externa | CODIGO | src/modules/orders/order.status.ts |
| PRD-PROB-01 | docs/PRD.md | Problema | Polling no GET /orders torna a integração lenta e cara | TRANSCRICAO | [09:00] Marcos |
| PRD-PROB-02 | docs/PRD.md | Risco de negócio | Atlas pode migrar para concorrente se não houver entrega até o fim do trimestre | TRANSCRICAO | [09:00] Marcos |
| PRD-PERS-01 | docs/PRD.md | Público-alvo | Usuários do OMS que representam o cliente cadastram via API com JWT | TRANSCRICAO | [09:32] Marcos |
| PRD-PERS-02 | docs/PRD.md | Público-alvo | ADMIN reprocessa eventos com falha | TRANSCRICAO | [09:36] Sofia |
| PRD-CEN-01 | docs/PRD.md | Cenário | Filtro "só SHIPPED e DELIVERED" | TRANSCRICAO | [09:33] Marcos |
| PRD-CEN-02 | docs/PRD.md | Cenário | Cliente em manutenção planejada de 2 h | TRANSCRICAO | [09:16] Diego |
| PRD-CEN-03 | docs/PRD.md | Cenário | Rotação de secret após vazamento | TRANSCRICAO | [09:22] Diego |
| PRD-OBJ-01 | docs/PRD.md | Métrica | Latência abaixo de 10 s até a primeira entrega | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Métrica | 3 de 3 clientes em produção até o fim de novembro | TRANSCRICAO | [09:45] Marcos |
| PRD-OBJ-03 | docs/PRD.md | Métrica | Janela de retentativa de ~15 h | TRANSCRICAO | [09:17] Diego |
| PRD-OBJ-04 | docs/PRD.md | Métrica | Entrega em 3 sprints, com revisão de segurança | TRANSCRICAO | [09:47] Larissa |
| PRD-OUT-01 | docs/PRD.md | Fora de escopo | Aviso por e-mail fica para a próxima fase | TRANSCRICAO | [09:37] Larissa |
| PRD-OUT-02 | docs/PRD.md | Fora de escopo | Dashboard visual é projeto do frontend | TRANSCRICAO | [09:40] Larissa |
| PRD-OUT-03 | docs/PRD.md | Fora de escopo | Rate limiting: observar e decidir depois | TRANSCRICAO | [09:39] Larissa |
| PRD-OUT-04 | docs/PRD.md | Fora de escopo | Webhooks inbound | TRANSCRICAO | [09:02] Marcos |
| PRD-OUT-05 | docs/PRD.md | Fora de escopo | Ordenação global e exactly-once | TRANSCRICAO | [09:14] Marcos |
| PRD-OUT-06 | docs/PRD.md | Fora de escopo | Arquivamento após ~30 dias | TRANSCRICAO | [09:08] Diego |
| PRD-OUT-07 | docs/PRD.md | Fora de escopo | Itens do pedido no payload | TRANSCRICAO | [09:43] Diego |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastro de webhook com secret gerada pelo OMS | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | customerId no body ou path, não no JWT | TRANSCRICAO | [09:32] Larissa |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Listar webhooks de um cliente | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Editar webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Remover webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Filtro de eventos por status | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Notificação HTTP com os dados básicos do pedido | TRANSCRICAO | [09:43] Diego |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Notificação assinada com HMAC-SHA256 | TRANSCRICAO | [09:20] Sofia |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Rotação de secret com carência de 24 h | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | X-Event-Id e X-Webhook-Id em toda notificação | TRANSCRICAO | [09:44] Sofia |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Retry automático, 5 vezes, de 1 min a 12 h | TRANSCRICAO | [09:17] Larissa |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | DLQ com motivo da falha | TRANSCRICAO | [09:18] Diego |
| PRD-FR-13 | docs/PRD.md | Requisito Funcional | Reprocessamento por ADMIN com auditoria | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-14 | docs/PRD.md | Requisito Funcional | Histórico das últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-15 | docs/PRD.md | Requisito Funcional | Recusar URL sem https | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Latência < 10 s, com 2 s de polling aceitos | TRANSCRICAO | [09:10] Larissa |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Cliente lento não afeta a mudança de status | TRANSCRICAO | [09:04] Bruno |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Status alterado sempre com evento registrado | TRANSCRICAO | [09:40] Bruno |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | At-least-once | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | Ordenação só por pedido, com um único worker | TRANSCRICAO | [09:13] Larissa |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Timeout de 10 s | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | Limite de 64 KB, com erro e sem truncamento | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | Secret única por webhook | TRANSCRICAO | [09:21] Sofia |
| PRD-NFR-09 | docs/PRD.md | Restrição | Sem infraestrutura nova | TRANSCRICAO | [09:07] Diego |
| PRD-NFR-10 | docs/PRD.md | Requisito Não Funcional | Envio em processo separado da API | TRANSCRICAO | [09:11] Diego |
| PRD-DEP-01 | docs/PRD.md | Dependência | Revisão de segurança com pelo menos 2 dias úteis | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-02 | docs/PRD.md | Dependência | Documentação no portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos |
| PRD-DEP-03 | docs/PRD.md | Dependência | Confirmação do prazo com a Atlas | TRANSCRICAO | [09:47] Marcos |
| PRD-DEP-04 | docs/PRD.md | Dependência | Sessão de revisão do design com Bruno e Diego | TRANSCRICAO | [09:50] Larissa |
| PRD-RISK-01 | docs/PRD.md | Risco | Atraso na entrega e perda da Atlas | TRANSCRICAO | [09:00] Marcos |
| PRD-RISK-02 | docs/PRD.md | Risco | Cliente não deduplica | TRANSCRICAO | [09:25] Sofia |
| PRD-RISK-03 | docs/PRD.md | Risco | Cliente fora do ar por mais de 15 h | TRANSCRICAO | [09:17] Marcos |
| PRD-RISK-04 | docs/PRD.md | Risco | Rajada de notificações para o cliente | TRANSCRICAO | [09:38] Diego |
| PRD-RISK-05 | docs/PRD.md | Risco | Vazamento de secret pelo cliente | TRANSCRICAO | [09:22] Diego |
| PRD-AC-01 | docs/PRD.md | Critério de aceitação | Cadastro https com filtro devolve a secret | TRANSCRICAO | [09:31] Marcos |
| PRD-AC-04 | docs/PRD.md | Critério de aceitação | Status não assinado não gera notificação | TRANSCRICAO | [09:34] Bruno |
| PRD-AC-05 | docs/PRD.md | Critério de aceitação | Cliente valida a assinatura com a secret | TRANSCRICAO | [09:20] Sofia |
| PRD-AC-06 | docs/PRD.md | Critério de aceitação | Retentativas dentro da janela de ~15 h | TRANSCRICAO | [09:17] Diego |
| PRD-AC-08 | docs/PRD.md | Critério de aceitação | Secret anterior aceita por 24 h após a rotação | TRANSCRICAO | [09:21] Sofia |
| PRD-AC-09 | docs/PRD.md | Critério de aceitação | Histórico das últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-AC-02 | docs/PRD.md | Critério de aceitação | URL http é recusada | TRANSCRICAO | [09:23] Sofia |
| PRD-AC-03 | docs/PRD.md | Critério de aceitação | Notificação em até 10 s | TRANSCRICAO | [09:02] Marcos |
| PRD-AC-07 | docs/PRD.md | Critério de aceitação | Reprocessamento da DLQ só por ADMIN | TRANSCRICAO | [09:36] Larissa |
| PRD-TEST-01 | docs/PRD.md | Estratégia de teste | Vitest e Supertest já usados nos testes de pedidos | CODIGO | tests/orders.test.ts |
| PRD-TEST-02 | docs/PRD.md | Estratégia de teste | Revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |

## RFC

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| RFC-META-01 | docs/RFC.md | Metadado | Revisores = participantes da reunião | TRANSCRICAO | [09:50] Larissa |
| RFC-CTX-01 | docs/RFC.md | Contexto | Para os clientes, abaixo de 10 s já é "tempo real" | TRANSCRICAO | [09:02] Marcos |
| RFC-CTX-02 | docs/RFC.md | Contexto | Transação de changeStatus: pedido, histórico e estoque | CODIGO | src/modules/orders/order.service.ts |
| RFC-PROP-01 | docs/RFC.md | Proposta | publishWebhookEvent(tx, order, from, to) na transação | TRANSCRICAO | [09:41] Bruno |
| RFC-PROP-02 | docs/RFC.md | Proposta | Worker separado com polling de 2 s | TRANSCRICAO | [09:09] Diego |
| RFC-PROP-03 | docs/RFC.md | Proposta | Módulo src/modules/webhooks no padrão do projeto | TRANSCRICAO | [09:27] Bruno |
| RFC-ALT-1 | docs/RFC.md | Alternativa descartada | Disparo síncrono no changeStatus | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-2 | docs/RFC.md | Alternativa descartada | Redis Streams / Redis Cluster | TRANSCRICAO | [09:07] Larissa |
| RFC-ALT-3 | docs/RFC.md | Alternativa descartada | Trigger do MySQL para acordar o worker | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-4 | docs/RFC.md | Alternativa descartada | Retry indefinido ou só 3 tentativas | TRANSCRICAO | [09:16] Diego |
| RFC-ALT-5 | docs/RFC.md | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-6 | docs/RFC.md | Alternativa descartada | Secret global | TRANSCRICAO | [09:21] Sofia |
| RFC-ALT-7 | docs/RFC.md | Alternativa descartada | Renderizar o payload no envio | TRANSCRICAO | [09:52] Larissa |
| RFC-Q1 | docs/RFC.md | Questão em aberto | Rate limiting de saída | TRANSCRICAO | [09:38] Diego |
| RFC-Q2 | docs/RFC.md | Questão em aberto | Escalar para mais de um worker | TRANSCRICAO | [09:13] Diego |
| RFC-Q3 | docs/RFC.md | Questão em aberto | "5 tentativas" vs. 5 intervalos | TRANSCRICAO | [09:17] Diego |
| RFC-Q4 | docs/RFC.md | Questão em aberto | Assinatura durante a carência de 24 h | TRANSCRICAO | [09:21] Sofia |
| RFC-Q5 | docs/RFC.md | Questão em aberto | X-Timestamp fora da assinatura | TRANSCRICAO | [09:44] Diego |
| RFC-Q6 | docs/RFC.md | Questão em aberto | Armazenamento da secret (revisão de segurança) | TRANSCRICAO | [09:46] Sofia |
| RFC-Q7 | docs/RFC.md | Questão em aberto | Endurecer as permissões do CRUD depois | TRANSCRICAO | [09:37] Sofia |
| RFC-Q7-COD | docs/RFC.md | Restrição | User não tem vínculo com Customer; roles ADMIN/OPERATOR | CODIGO | prisma/schema.prisma |
| RFC-Q8 | docs/RFC.md | Questão em aberto | Ordenação por pedido com retry | TRANSCRICAO | [09:12] Diego |
| RFC-Q9 | docs/RFC.md | Questão em aberto | Criação do pedido gera evento? Só changeStatus foi discutido | TRANSCRICAO | [09:40] Bruno |
| RFC-IMP-01 | docs/RFC.md | Cronograma | 3 sprints, com revisão no fim | TRANSCRICAO | [09:46] Larissa |
| RFC-IMP-02 | docs/RFC.md | Cronograma | Prazo da Atlas: fim de novembro | TRANSCRICAO | [09:45] Marcos |
| RFC-RISK-01 | docs/RFC.md | Risco | Transação de status mais pesada | TRANSCRICAO | [09:04] Bruno |
| RFC-RISK-05 | docs/RFC.md | Risco | Prazo apertado; escopo enxuto | TRANSCRICAO | [09:48] Larissa |

## ADRs

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Outbox no MySQL na mesma transação | TRANSCRICAO | [09:08] Larissa |
| ADR-001-CTX | docs/adrs/ADR-001-outbox-no-mysql.md | Contexto | changeStatus em prisma.$transaction com estoque e histórico | CODIGO | src/modules/orders/order.service.ts |
| ADR-001-D2 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Índices em status e created_at; estados do evento | TRANSCRICAO | [09:08] Diego |
| ADR-001-ALT-1 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa | Síncrono está fora de questão | TRANSCRICAO | [09:06] Diego |
| ADR-001-ALT-2 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa | Redis Cluster é overengineering | TRANSCRICAO | [09:07] Diego |
| ADR-002 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Worker em polling de 2 s | TRANSCRICAO | [09:10] Larissa |
| ADR-002-D2 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Processo separado; src/worker.ts e npm run worker | TRANSCRICAO | [09:11] Larissa |
| ADR-002-D3 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | PrismaClient próprio, mesma DATABASE_URL | TRANSCRICAO | [09:30] Bruno |
| ADR-002-D3-COD | docs/adrs/ADR-002-worker-separado-em-polling.md | Integração | createPrismaClient() reutilizável | CODIGO | src/config/database.ts |
| ADR-002-D4 | docs/adrs/ADR-002-worker-separado-em-polling.md | Restrição | Single-worker; ordenação implícita por order_id | TRANSCRICAO | [09:12] Diego |
| ADR-002-ALT-1 | docs/adrs/ADR-002-worker-separado-em-polling.md | Alternativa | Trigger do MySQL não notifica processo externo | TRANSCRICAO | [09:09] Diego |
| ADR-002-ALT-2 | docs/adrs/ADR-002-worker-separado-em-polling.md | Alternativa | Worker dentro da API cai junto no restart | TRANSCRICAO | [09:11] Diego |
| ADR-002-ALT-3 | docs/adrs/ADR-002-worker-separado-em-polling.md | Alternativa adiada | Múltiplos workers com partição ou lock | TRANSCRICAO | [09:13] Diego |
| ADR-003 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Decisão | 5 tentativas, backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Larissa |
| ADR-003-D2 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Decisão | DLQ em tabela webhook_dead_letter | TRANSCRICAO | [09:18] Diego |
| ADR-003-D4 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Decisão | Replay via POST /admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:35] Diego |
| ADR-003-D5 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Decisão | Replay exige ADMIN, com requireRole existente | TRANSCRICAO | [09:36] Larissa |
| ADR-003-D5-COD | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Integração | requireRole(...roles) já implementado | CODIGO | src/middlewares/auth.middleware.ts |
| ADR-003-ALT-1 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Alternativa | Retry indefinido deixa evento pendurado | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-2 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Alternativa | 3 tentativas é pouco | TRANSCRICAO | [09:16] Bruno |
| ADR-003-ALT-3 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Alternativa | Marcar failed na própria outbox | TRANSCRICAO | [09:17] Larissa |
| ADR-004 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | HMAC-SHA256 sobre o corpo, secret por endpoint, carência de 24 h | TRANSCRICAO | [09:22] Sofia |
| ADR-004-D1 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | Algoritmo SHA-256 | TRANSCRICAO | [09:20] Sofia |
| ADR-004-D2 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | Configuração guarda url, secret, customer_id e ativo | TRANSCRICAO | [09:21] Bruno |
| ADR-004-D5 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Restrição | TLS obrigatório (https) | TRANSCRICAO | [09:23] Sofia |
| ADR-004-ALT-1 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Alternativa | Secret global | TRANSCRICAO | [09:21] Sofia |
| ADR-004-CONS-1 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Trade-off | Secret recuperável, ao contrário de passwordHash | CODIGO | prisma/schema.prisma |
| ADR-004-CONS-2 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Trade-off | Estender o redact do logger para a secret | CODIGO | src/shared/logger/index.ts |
| ADR-005 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Decisão | At-least-once com X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| ADR-005-D2 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Decisão | UUID gerado na entrada da outbox | TRANSCRICAO | [09:25] Diego |
| ADR-005-D4 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Dependência | Documentar no portal do desenvolvedor | TRANSCRICAO | [09:26] Marcos |
| ADR-005-ALT-1 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Alternativa | Exactly-once exige coordenação dos dois lados | TRANSCRICAO | [09:25] Diego |
| ADR-005-CONS-1 | docs/adrs/ADR-005-at-least-once-com-x-event-id.md | Trade-off | Joga a responsabilidade para o cliente | TRANSCRICAO | [09:25] Sofia |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Reuso máximo dos padrões existentes | TRANSCRICAO | [09:30] Larissa |
| ADR-006-D1 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Módulo src/modules/webhooks no padrão controller/service/repository/routes/schemas | TRANSCRICAO | [09:27] Bruno |
| ADR-006-D1-COD | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Padrão do código | Estrutura de módulo de referência | CODIGO | src/modules/orders/order.routes.ts |
| ADR-006-D2 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Prefixo WEBHOOK_ em todos os códigos de erro | TRANSCRICAO | [09:29] Larissa |
| ADR-006-D2-COD | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Padrão do código | AppError e subclasses com errorCode | CODIGO | src/shared/errors/http-errors.ts |
| ADR-006-D3 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Pino, sem logger novo | TRANSCRICAO | [09:29] Bruno |
| ADR-006-D4-COD | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Padrão do código | errorMiddleware trata AppError, Zod e Prisma | CODIGO | src/middlewares/error.middleware.ts |
| ADR-006-D6 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | UUID como chave primária | TRANSCRICAO | [09:51] Larissa |
| ADR-006-ALT-2 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Alternativa | Id autoincremental | TRANSCRICAO | [09:51] Diego |
| ADR-006-CONS-1 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Trade-off | validate() converte ZodError em VALIDATION_ERROR | CODIGO | src/middlewares/validate.middleware.ts |
| ADR-007 | docs/adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md | Decisão | Snapshot do payload na inserção | TRANSCRICAO | [09:52] Bruno |
| ADR-007-D1 | docs/adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md | Decisão | Filtro de eventos na inserção | TRANSCRICAO | [09:34] Bruno |
| ADR-007-D2 | docs/adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md | Decisão | Uma linha por webhook, mesmo event_id; X-Webhook-Id distingue | TRANSCRICAO | [09:44] Sofia |
| ADR-007-D4 | docs/adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md | Decisão | Campos do payload JSON | TRANSCRICAO | [09:43] Diego |
| ADR-007-D5 | docs/adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md | Requisito Não Funcional | Limite de 64 KB | TRANSCRICAO | [09:24] Diego |
| ADR-007-ALT-1 | docs/adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md | Alternativa | Filtrar no envio | TRANSCRICAO | [09:34] Diego |
| ADR-007-ALT-4 | docs/adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md | Alternativa | Truncar payload grande | TRANSCRICAO | [09:23] Sofia |

## FDD

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| FDD-CTX-01 | docs/FDD.md | Contexto | Rotas montadas em /api/v1 | CODIGO | src/app.ts |
| FDD-CTX-02 | docs/FDD.md | Contexto | Validação da transição com canTransition | CODIGO | src/modules/orders/order.status.ts |
| FDD-OBJ-01 | docs/FDD.md | Objetivo técnico | Latência ≤ 10 s, polling de 2 s | TRANSCRICAO | [09:09] Diego |
| FDD-OBJ-02 | docs/FDD.md | Objetivo técnico | Atomicidade entre status e evento | TRANSCRICAO | [09:40] Bruno |
| FDD-OBJ-03 | docs/FDD.md | Objetivo técnico | Janela de recuperação de ~14 h 36 min | TRANSCRICAO | [09:17] Diego |
| FDD-OBJ-04 | docs/FDD.md | Objetivo técnico | Nenhuma dependência nova | TRANSCRICAO | [09:29] Bruno |
| FDD-OBJ-05 | docs/FDD.md | Objetivo técnico | Ordenação por pedido com single-worker | TRANSCRICAO | [09:13] Larissa |
| FDD-EXC-01 | docs/FDD.md | Exclusão | Webhooks inbound | TRANSCRICAO | [09:02] Marcos |
| FDD-EXC-02 | docs/FDD.md | Exclusão | E-mail de falha | TRANSCRICAO | [09:37] Larissa |
| FDD-EXC-03 | docs/FDD.md | Exclusão | Rate limiting | TRANSCRICAO | [09:39] Larissa |
| FDD-EXC-04 | docs/FDD.md | Exclusão | Dashboard | TRANSCRICAO | [09:40] Larissa |
| FDD-EXC-05 | docs/FDD.md | Exclusão | Arquivamento | TRANSCRICAO | [09:08] Diego |
| FDD-EXC-06 | docs/FDD.md | Exclusão | Múltiplos workers | TRANSCRICAO | [09:13] Diego |
| FDD-EXC-07 | docs/FDD.md | Exclusão | Ordenação global e exactly-once | TRANSCRICAO | [09:25] Diego |
| FDD-EXC-08 | docs/FDD.md | Exclusão | Itens no payload | TRANSCRICAO | [09:43] Diego |
| FDD-EXC-09 | docs/FDD.md | Exclusão | Evento na criação do pedido | CODIGO | src/modules/orders/order.service.ts |
| FDD-FLUXO-01 | docs/FDD.md | Fluxo | publishWebhookEvent após orderStatusHistory.create, na mesma transação | TRANSCRICAO | [09:40] Bruno |
| FDD-FLUXO-02 | docs/FDD.md | Fluxo | Função recebe tx, sem injetar repository | TRANSCRICAO | [09:41] Diego |
| FDD-FLUXO-03 | docs/FDD.md | Fluxo | Sem webhook interessado, nada é gravado | TRANSCRICAO | [09:34] Bruno |
| FDD-FLUXO-04 | docs/FDD.md | Fluxo | event_id com o pacote uuid já instalado | CODIGO | package.json |
| FDD-FLUXO-05 | docs/FDD.md | Fluxo | Falha na outbox faz rollback de tudo | TRANSCRICAO | [09:41] Diego |
| FDD-FLUXO-06 | docs/FDD.md | Fluxo | Worker: lote pequeno dos pendentes mais antigos | TRANSCRICAO | [09:08] Diego |
| FDD-FLUXO-07 | docs/FDD.md | Fluxo | Shutdown por SIGINT/SIGTERM como no server.ts | CODIGO | src/server.ts |
| FDD-FLUXO-08 | docs/FDD.md | Fluxo | Payload > 64 KB vai para a DLQ sem retry | TRANSCRICAO | [09:23] Sofia |
| FDD-FLUXO-09 | docs/FDD.md | Fluxo | Histórico de entregas com resposta e duração | TRANSCRICAO | [09:34] Marcos |
| FDD-FLUXO-10 | docs/FDD.md | Fluxo (proposta) | Segurar eventos seguintes do mesmo pedido e endpoint durante retry | TRANSCRICAO | [09:13] Larissa |
| FDD-FLUXO-11 | docs/FDD.md | Fluxo | Replay recoloca como pendente | TRANSCRICAO | [09:18] Diego |
| FDD-FLUXO-12 | docs/FDD.md | Fluxo | Replay registra quem executou | TRANSCRICAO | [09:36] Sofia |
| FDD-FLUXO-13 | docs/FDD.md | Fluxo | Rotação mantém a anterior por 24 h | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | POST /api/v1/webhooks | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | GET /api/v1/webhooks?customerId= | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-02-COD | docs/FDD.md | Contrato | Resposta paginada com paginated() | CODIGO | src/shared/http/response.ts |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato | PATCH /api/v1/webhooks/:id | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | DELETE /api/v1/webhooks/:id | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | GET /api/v1/webhooks/:id/deliveries (100 itens) | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | POST /api/v1/webhooks/:id/rotate-secret | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | Requisição outbound: headers | TRANSCRICAO | [09:44] Diego |
| FDD-CONTRATO-07B | docs/FDD.md | Contrato | Header X-Webhook-Id | TRANSCRICAO | [09:44] Sofia |
| FDD-CONTRATO-07C | docs/FDD.md | Contrato | Payload com event_type order.status_changed | TRANSCRICAO | [09:43] Diego |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | POST /api/v1/admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:35] Diego |
| FDD-CONTRATO-FMT | docs/FDD.md | Contrato | Formato de erro { error: { code, message, details } } | CODIGO | src/middlewares/error.middleware.ts |
| FDD-ERR-01 | docs/FDD.md | Erro | WEBHOOK_NOT_FOUND | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-02 | docs/FDD.md | Erro | WEBHOOK_INVALID_URL | TRANSCRICAO | [09:23] Sofia |
| FDD-ERR-03 | docs/FDD.md | Erro | WEBHOOK_SECRET_REQUIRED | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-04 | docs/FDD.md | Erro | Prefixo WEBHOOK_ para todo o módulo | TRANSCRICAO | [09:29] Larissa |
| FDD-ERR-05 | docs/FDD.md | Erro | WEBHOOK_PAYLOAD_TOO_LARGE | TRANSCRICAO | [09:24] Larissa |
| FDD-ERR-06 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_TIMEOUT | TRANSCRICAO | [09:42] Diego |
| FDD-ERR-07 | docs/FDD.md | Erro | WEBHOOK_MAX_ATTEMPTS_EXCEEDED | TRANSCRICAO | [09:17] Larissa |
| FDD-ERR-08 | docs/FDD.md | Erro | FORBIDDEN para não-ADMIN no replay | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-ERR-09 | docs/FDD.md | Erro | WEBHOOK_INVALID_URL no service porque validate() mascara o código | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-ERR-10 | docs/FDD.md | Erro | Classes estendem BadRequestError, ConflictError e AppError | CODIGO | src/shared/errors/app-error.ts |
| FDD-RES-01 | docs/FDD.md | Resiliência | Timeout de 10 s | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Resiliência | Backoff fixo de 5 intervalos | TRANSCRICAO | [09:17] Diego |
| FDD-RES-03 | docs/FDD.md | Resiliência | DLQ como fallback | TRANSCRICAO | [09:18] Diego |
| FDD-RES-04 | docs/FDD.md | Resiliência | Isolamento por processo separado | TRANSCRICAO | [09:11] Diego |
| FDD-RES-05 | docs/FDD.md | Resiliência | Recuperação de crash coberta pelo at-least-once | TRANSCRICAO | [09:24] Diego |
| FDD-OBS-01 | docs/FDD.md | Observabilidade | Logs estruturados no Pino existente | CODIGO | src/shared/logger/index.ts |
| FDD-OBS-02 | docs/FDD.md | Observabilidade | Log de auditoria do replay | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-03 | docs/FDD.md | Observabilidade | Redact da secret nos logs | TRANSCRICAO | [09:22] Diego |
| FDD-OBS-04 | docs/FDD.md | Observabilidade | Métrica de latência para a meta de < 10 s | TRANSCRICAO | [09:02] Marcos |
| FDD-OBS-05 | docs/FDD.md | Observabilidade | Volume por webhook como subsídio para o rate limiting | TRANSCRICAO | [09:39] Larissa |
| FDD-OBS-06 | docs/FDD.md | Observabilidade | Correlação com requestId da API | CODIGO | src/middlewares/request-logger.middleware.ts |
| FDD-DEP-01 | docs/FDD.md | Dependência | MySQL 8 já em uso | CODIGO | docker-compose.yml |
| FDD-DEP-02 | docs/FDD.md | Dependência | Node ≥ 20 (fetch e AbortSignal.timeout nativos) | CODIGO | package.json |
| FDD-DEP-03 | docs/FDD.md | Dependência | Build do worker com tsconfig.build.json | CODIGO | tsconfig.build.json |
| FDD-DEP-04 | docs/FDD.md | Dependência | Revisão de segurança bloqueia o deploy | TRANSCRICAO | [09:46] Sofia |
| FDD-CA-01 | docs/FDD.md | Critério de aceite | Uma linha PENDING por webhook interessado, mesmo eventId | TRANSCRICAO | [09:25] Diego |
| FDD-CA-02 | docs/FDD.md | Critério de aceite | Nenhuma linha se nenhum webhook assina o status | TRANSCRICAO | [09:34] Bruno |
| FDD-CA-04 | docs/FDD.md | Critério de aceite | Entrega em até 10 s com o cliente respondendo 200 | TRANSCRICAO | [09:10] Larissa |
| FDD-CA-05 | docs/FDD.md | Critério de aceite | X-Signature recomputável com HMAC-SHA256 do corpo bruto | TRANSCRICAO | [09:22] Sofia |
| FDD-CA-06 | docs/FDD.md | Critério de aceite | Progressão de retry e DLQ após a 6ª falha | TRANSCRICAO | [09:17] Diego |
| FDD-CA-08 | docs/FDD.md | Critério de aceite | http:// devolve WEBHOOK_INVALID_URL | TRANSCRICAO | [09:23] Sofia |
| FDD-CA-09 | docs/FDD.md | Critério de aceite | Duas secrets válidas por 24 h após a rotação | TRANSCRICAO | [09:21] Sofia |
| FDD-CA-10 | docs/FDD.md | Critério de aceite | Deliveries com no máximo 100 itens | TRANSCRICAO | [09:34] Marcos |
| FDD-CA-11 | docs/FDD.md | Critério de aceite | Nenhum log com o valor da secret | TRANSCRICAO | [09:22] Diego |
| FDD-CA-03 | docs/FDD.md | Critério de aceite | Rollback com InsufficientStockError não cria evento | CODIGO | src/shared/errors/http-errors.ts |
| FDD-CA-07 | docs/FDD.md | Critério de aceite | Replay mantém eventId; OPERATOR recebe 403 | TRANSCRICAO | [09:36] Sofia |
| FDD-CA-12 | docs/FDD.md | Critério de aceite | Reentrega com o mesmo X-Event-Id após crash | TRANSCRICAO | [09:25] Diego |
| FDD-INT-01 | docs/FDD.md | Integração | changeStatus chama publishWebhookEvent | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-02 | docs/FDD.md | Integração | Novos modelos e relação em Customer; UUID Char(36) | CODIGO | prisma/schema.prisma |
| FDD-INT-03 | docs/FDD.md | Integração | Erros WEBHOOK_* estendem as classes existentes | CODIGO | src/shared/errors/http-errors.ts |
| FDD-INT-04 | docs/FDD.md | Integração | errorMiddleware sem alteração | CODIGO | src/middlewares/error.middleware.ts |
| FDD-INT-05 | docs/FDD.md | Integração | authenticate e requireRole reutilizados | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INT-06 | docs/FDD.md | Integração | Redact de secret e previousSecret | CODIGO | src/shared/logger/index.ts |
| FDD-INT-07 | docs/FDD.md | Integração | Montagem em buildControllers | CODIGO | src/app.ts |
| FDD-INT-08 | docs/FDD.md | Integração | Rotas /webhooks e /admin/webhooks em buildApiRouter | CODIGO | src/routes/index.ts |
| FDD-INT-09 | docs/FDD.md | Integração | Worker no modelo do server.ts | CODIGO | src/server.ts |
| FDD-INT-10 | docs/FDD.md | Integração | events validado com z.nativeEnum(OrderStatus) | CODIGO | src/modules/orders/order.schemas.ts |
| FDD-INT-11 | docs/FDD.md | Integração | Scripts worker e start:worker | CODIGO | package.json |
| FDD-INT-12 | docs/FDD.md | Integração | Limpeza das tabelas novas no beforeEach | CODIGO | tests/setup.ts |
| FDD-INT-13 | docs/FDD.md | Integração | Factory de WebhookEndpoint | CODIGO | tests/helpers/factories.ts |
| FDD-INT-14 | docs/FDD.md | Integração | Controller no padrão try/next(err) | CODIGO | src/modules/orders/order.controller.ts |
| FDD-INT-15 | docs/FDD.md | Integração | Nome das tabelas webhook_outbox e webhook_dead_letter | TRANSCRICAO | [09:18] Diego |
| FDD-INT-16 | docs/FDD.md | Integração | webhook.worker.ts dentro do módulo | TRANSCRICAO | [09:28] Bruno |
| FDD-RISK-01 | docs/FDD.md | Risco | changeStatus mais lento | TRANSCRICAO | [09:04] Bruno |
| FDD-RISK-03 | docs/FDD.md | Risco | Cliente lento atrasa o lote (single-worker) | TRANSCRICAO | [09:12] Diego |
| FDD-RISK-05 | docs/FDD.md | Risco | Secret recuperável no banco | TRANSCRICAO | [09:46] Sofia |
| FDD-RISK-07 | docs/FDD.md | Risco | Crescimento das tabelas sem arquivamento | TRANSCRICAO | [09:08] Diego |
