# PRD — Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Product Manager** | Marcos |
| **Tech Lead** | Larissa |
| **Status** | Aprovado na reunião técnica; documentação em revisão |
| **Data** | 2026-12-09 |
| **Documentos técnicos** | [RFC](RFC.md) · [FDD](FDD.md) · [ADRs](adrs/) · [Tracker](TRACKER.md) |

## 1. Resumo e contexto da feature

O Order Management System (OMS) vai **avisar os clientes B2B, por webhook, sempre que o status de um pedido mudar**. O cliente cadastra uma URL `https`, escolhe de quais status quer ser avisado e recebe uma chamada HTTP assinada a cada mudança. Isso substitui a consulta periódica que esses clientes fazem hoje.

Hoje o OMS não tem nenhum mecanismo de notificação externa. O ciclo de vida do pedido (`PENDING → PAID → PROCESSING → SHIPPED → DELIVERED`, com `CANCELLED`) é controlado por uma máquina de estados (`src/modules/orders/order.status.ts`). Nada sai do sistema quando um estado muda.

## 2. Problema e motivação

- Três clientes B2B (**Atlas Comercial, MaxDistribuição e Nova Cargo**) pediram formalmente para ser notificados em tempo real das mudanças de status ([09:00] Marcos).
- Hoje eles fazem polling no `GET /orders`, o que deixa a integração **lenta e cara** para eles ([09:00] Marcos).
- **Risco comercial:** a Atlas sinalizou que pode migrar para um concorrente se a solução não sair até o fim do trimestre ([09:00] Marcos).

## 3. Público-alvo e cenários de uso

| Persona | Necessidade |
|---|---|
| **Cliente B2B integrador** (Atlas, MaxDistribuição, Nova Cargo) | Receber mudanças de status sem polling, verificar a autenticidade e consultar o histórico de entregas |
| **Usuário do OMS que representa o cliente** ([09:32] Marcos) | Cadastrar e manter os webhooks pela API, autenticado com JWT do OMS |
| **Administrador do OMS (role ADMIN)** | Reprocessar eventos que falharam de vez ([09:36] Sofia) |

**Cenários**

1. **Atualização de entrega.** A Nova Cargo só quer saber quando o pedido vira `SHIPPED` ou `DELIVERED`. Ela cadastra o webhook com esse filtro e só recebe esses eventos ([09:33] Marcos).
2. **Cliente em manutenção.** O endpoint da MaxDistribuição fica 2 h fora do ar. Os eventos são retentados automaticamente e entregues quando ele volta, sem perda ([09:16] Diego).
3. **Secret vazada.** O cliente rotaciona a secret pela API. A antiga continua aceita por 24 h enquanto ele atualiza os sistemas ([09:21] Sofia).
4. **Falha prolongada.** Depois de ~15 h de falhas, o evento fica guardado. Um ADMIN o reenvia quando o cliente pede ([09:18] Diego).
5. **Suporte.** O cliente consulta as últimas 100 entregas para investigar o que recebeu ([09:34] Marcos).

## 4. Objetivos e métricas de sucesso

| ID | Objetivo | Métrica | Meta | Origem |
|---|---|---|---|---|
| PRD-OBJ-01 | Notificar "em tempo real" | Tempo entre a mudança de status e a primeira entrega bem-sucedida | **< 10 s** ("qualquer coisa abaixo de 10 segundos"), com polling de 2 s | [09:02] Marcos, [09:10] Larissa |
| PRD-OBJ-02 | Reter os clientes que pediram a feature | Clientes B2B solicitantes com webhook em produção | **3 de 3** até o fim de novembro | [09:00] Marcos, [09:45] Marcos |
| PRD-OBJ-03 | Não perder notificações por indisponibilidade do cliente | Janela de retentativa automática | **~15 h** (5 retentativas); 0 eventos perdidos sem registro na DLQ | [09:17] Diego, [09:18] Diego |
| PRD-OBJ-04 | Entregar no prazo combinado | Sprints até a produção | **3 sprints**, com revisão de segurança | [09:46] Larissa, [09:47] Larissa |

## 5. Escopo

### 5.1 Incluso

- Webhooks **outbound** (do OMS para o cliente) de mudança de status de pedido ([09:02] Marcos).
- API de cadastro, listagem, edição e remoção de webhooks, com filtro por status.
- Assinatura das notificações, com secret por webhook e rotação.
- Retentativas automáticas, fila de falhas e reprocessamento manual por um ADMIN.
- Histórico das últimas 100 entregas por webhook.

### 5.2 Fora de escopo

| ID | Item | Situação na reunião |
|---|---|---|
| PRD-OUT-01 | **Aviso por e-mail** ao cliente quando o webhook falha repetidamente | Descartado nesta fase; "talvez próxima fase, depois que a gente medir o impacto" ([09:37] Larissa) |
| PRD-OUT-02 | **Dashboard visual** para o cliente ver os webhooks | Descartado: "só endpoints"; o painel é um projeto separado do time de frontend ([09:40] Larissa) |
| PRD-OUT-03 | **Rate limiting** dos envios para o cliente | Adiado: "observar e decidir depois" ([09:39] Larissa) |
| PRD-OUT-04 | **Webhooks inbound** (cliente enviando para o OMS) | Descartado: "eles querem receber, não mandar" ([09:02] Marcos) |
| PRD-OUT-05 | **Ordenação global** dos eventos e garantia **exactly-once** | Descartados ([09:13] Larissa, [09:14] Marcos, [09:25] Diego) |
| PRD-OUT-06 | **Arquivamento** do histórico de eventos (~30 dias) | Adiado ([09:08] Diego) |
| PRD-OUT-07 | **Itens do pedido** dentro da notificação | Descartado; o cliente consulta `GET /orders/:id` ([09:43] Diego) |

## 6. Requisitos funcionais

| ID | Requisito | Origem |
|---|---|---|
| PRD-FR-01 | O cliente cadastra um webhook informando URL, cliente (`customerId`) e lista de status de interesse. A **secret é gerada pelo OMS** e devolvida na criação. | [09:31] Marcos |
| PRD-FR-02 | O `customerId` é informado no corpo ou no caminho, e não extraído do JWT. O cadastro é feito com JWT de usuário do OMS. | [09:32] Larissa, [09:32] Marcos |
| PRD-FR-03 | O cliente lista os webhooks de um cliente. | [09:33] Bruno |
| PRD-FR-04 | O cliente edita um webhook (URL, filtro de status, ativo ou inativo). | [09:33] Bruno, [09:21] Bruno |
| PRD-FR-05 | O cliente remove um webhook. | [09:33] Bruno |
| PRD-FR-06 | Cada webhook escolhe **de quais status** quer ser notificado. Mudanças para outros status não geram notificação para ele. | [09:33] Marcos, [09:34] Bruno |
| PRD-FR-07 | Toda mudança de status de pedido para um status assinado gera uma notificação HTTP para a URL cadastrada, com os dados básicos do pedido (sem os itens). | [09:00] Marcos, [09:43] Diego |
| PRD-FR-08 | Toda notificação é **assinada** (HMAC-SHA256) com a secret do webhook, para o cliente verificar origem e integridade. | [09:20] Sofia, [09:22] Sofia |
| PRD-FR-09 | O cliente **rotaciona a secret** pela API. A anterior continua válida por **24 h**. | [09:21] Sofia |
| PRD-FR-10 | Toda notificação traz um **identificador único do evento** (`X-Event-Id`) para o cliente descartar duplicatas, e o **identificador do webhook** (`X-Webhook-Id`). | [09:25] Diego, [09:44] Sofia |
| PRD-FR-11 | Uma entrega que falha é **retentada automaticamente** até 5 vezes, em intervalos crescentes (1 min a 12 h). | [09:17] Larissa |
| PRD-FR-12 | Depois das retentativas, o evento vai para uma **fila de falhas (DLQ)** com o motivo da falha. | [09:18] Diego |
| PRD-FR-13 | Um **ADMIN** reprocessa um evento da DLQ. A ação registra quem a executou. | [09:18] Diego, [09:36] Sofia |
| PRD-FR-14 | O cliente consulta o **histórico das últimas 100 entregas** de um webhook: sucesso ou falha, payload, resposta e tempo de resposta. | [09:34] Marcos |
| PRD-FR-15 | URLs que não usam `https` são **recusadas** no cadastro. | [09:23] Sofia |

## 7. Requisitos não funcionais

| ID | Requisito | Origem |
|---|---|---|
| PRD-NFR-01 | Latência de notificação abaixo de 10 s; o atraso máximo de 2 s do polling é aceito. | [09:02] Marcos, [09:10] Larissa |
| PRD-NFR-02 | A mudança de status do pedido não pode ficar mais lenta nem falhar por causa de um cliente lento ou fora do ar. | [09:04] Bruno |
| PRD-NFR-03 | Toda mudança de status que gera notificação tem o evento registrado na mesma operação. Não pode haver status alterado sem evento. | [09:40] Bruno |
| PRD-NFR-04 | Garantia de entrega **at-least-once**. O cliente precisa estar preparado para duplicatas. | [09:24] Diego |
| PRD-NFR-05 | Ordenação garantida só **por pedido**, enquanto houver um único processo de envio. | [09:13] Larissa |
| PRD-NFR-06 | Timeout de 10 s por chamada ao cliente. | [09:42] Diego |
| PRD-NFR-07 | Notificação limitada a 64 KB; acima disso, é erro, nunca truncamento. | [09:24] Larissa |
| PRD-NFR-08 | Secret **única por webhook**, nunca global. | [09:21] Sofia |
| PRD-NFR-09 | Sem infraestrutura nova: mesmo banco MySQL e mesma stack. | [09:07] Diego, [09:11] Diego |
| PRD-NFR-10 | O envio roda em processo separado da API, para sobreviver a restarts da API. | [09:11] Diego |

## 8. Decisões e trade-offs principais

| Decisão | Trade-off aceito | ADR |
|---|---|---|
| Notificação assíncrona via outbox no MySQL | Atraso de até 2 s em troca de nunca travar nem perder a mudança de status | [ADR-001](adrs/ADR-001-outbox-no-mysql.md), [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| 5 retentativas em ~15 h e depois DLQ | Cobre manutenções longas; acima disso, depende de um ADMIN | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) |
| HMAC-SHA256 com secret por webhook e carência de 24 h | Segurança verificável pelo cliente, com mais complexidade de gestão de secret | [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) |
| At-least-once com `X-Event-Id` | Simplicidade do nosso lado; o cliente precisa deduplicar | [ADR-005](adrs/ADR-005-at-least-once-com-x-event-id.md) |
| Reuso dos padrões do projeto | Entrega mais rápida e consistente, mas limitada às ferramentas atuais | [ADR-006](adrs/ADR-006-reuso-dos-padroes-do-projeto.md) |
| Payload enxuto, congelado no momento da mudança | Fiel ao momento da mudança; quem precisa dos itens faz outra chamada | [ADR-007](adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md) |

## 9. Dependências

| Dependência | Tipo | Origem |
|---|---|---|
| Revisão de segurança da Sofia, com pelo menos **2 dias úteis** antes do deploy | Interna, bloqueante | [09:46] Sofia |
| Documentação para o cliente no portal do desenvolvedor (assinatura, deduplicação, integração via API) | Produto | [09:26] Marcos, [09:40] Marcos |
| Confirmação do prazo com a Atlas | Comercial | [09:47] Marcos |
| Sessão de revisão do design com Bruno e Diego antes de codar | Processo | [09:50] Larissa |
| Clientes com endpoint `https` e capacidade de validar HMAC | Externa | [09:20] Sofia, [09:23] Sofia |

## 10. Riscos e mitigação

| ID | Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|---|
| PRD-RISK-01 | **Atraso na entrega** e perda da Atlas para um concorrente | Média | Alto | Escopo enxuto, com e-mail, dashboard e rate limiting fora ([09:48] Larissa). Estimativa de 3 sprints com a revisão incluída ([09:47] Larissa). Prazo confirmado com o cliente ([09:47] Marcos). |
| PRD-RISK-02 | **Cliente não deduplica** e processa a mesma mudança duas vezes | Média | Médio | Comportamento destacado no portal do desenvolvedor ([09:26] Marcos). O `X-Event-Id` é estável inclusive no reprocessamento. |
| PRD-RISK-03 | **Cliente fora do ar por mais de ~15 h** e sem saber que perdeu eventos | Baixa | Médio | DLQ com reprocessamento por um ADMIN. O aviso por e-mail fica para a próxima fase ([09:37] Larissa). |
| PRD-RISK-04 | **Rajada de notificações** sobrecarrega o cliente (ex.: 50 pedidos em 1 min) | Média | Médio | Monitorar o volume por webhook e decidir sobre rate limiting depois ([09:38] Diego, [09:39] Larissa). |
| PRD-RISK-05 | **Vazamento de secret** pelo cliente | Média | Alto | Secret por webhook e rotação com carência de 24 h ([09:21] Sofia, [09:22] Diego). |

## 11. Critérios de aceitação

| ID | Critério |
|---|---|
| PRD-AC-01 | Um usuário autenticado cadastra um webhook `https` com filtro de status e recebe a secret na resposta. |
| PRD-AC-02 | O cadastro de uma URL `http` é recusado com erro de validação. |
| PRD-AC-03 | Ao mudar o status de um pedido para um status assinado, o endpoint do cliente recebe a notificação em até 10 s. |
| PRD-AC-04 | Mudanças para status não assinados não geram notificação. |
| PRD-AC-05 | O cliente valida a assinatura da notificação com a secret recebida. |
| PRD-AC-06 | Com o endpoint fora do ar, as notificações são retentadas e entregues quando ele volta, dentro da janela de ~15 h. |
| PRD-AC-07 | Depois de esgotar as retentativas, o evento aparece na DLQ e um ADMIN consegue reprocessá-lo. Um OPERATOR não consegue. |
| PRD-AC-08 | Depois de rotacionar a secret, notificações assinadas continuam verificáveis com a secret anterior por 24 h. |
| PRD-AC-09 | O cliente consulta as últimas 100 entregas com status, payload, resposta e tempo. |

## 12. Estratégia de testes e validação

- **Testes de integração** com Vitest e Supertest, que já estão no projeto (`tests/orders.test.ts`, `tests/auth.test.ts`):
  - CRUD de webhooks;
  - geração do evento junto com a mudança de status;
  - ausência de evento quando a mudança falha (ex.: estoque insuficiente);
  - permissão `ADMIN` no reprocessamento.
- **Testes do worker** contra um servidor HTTP local de teste, simulando respostas 2xx, 5xx e lentidão acima de 10 s, para validar o retry, a DLQ e a assinatura.
- **Revisão de segurança** com a Sofia antes do deploy, com foco em assinatura e geração de secret ([09:46] Sofia).
- **Validação com os clientes:** piloto com a Atlas, que tem o prazo mais apertado, conferindo a latência (meta PRD-OBJ-01) e a verificação de assinatura do lado dela.
- Os critérios técnicos detalhados estão no [FDD §10](FDD.md#10-critérios-de-aceite-técnicos).
