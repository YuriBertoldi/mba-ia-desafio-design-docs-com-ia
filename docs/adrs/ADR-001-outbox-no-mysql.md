# ADR-001 — Padrão Outbox no MySQL existente

- **Status:** Aceito
- **Data da decisão:** reunião técnica de quinta-feira, [09:08]
- **Decisores:** Larissa (Tech Lead), Diego (Plataforma), Bruno (Pedidos)
- **Documentos relacionados:** [RFC](../RFC.md) · [FDD §4.1](../FDD.md#41-criação-do-evento-na-outbox) · [ADR-002](ADR-002-worker-separado-em-polling.md)

## Contexto

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) querem ser notificados quando o status dos pedidos muda. Hoje eles fazem polling no `GET /orders` ([09:00] Marcos).

A mudança de status acontece em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`). Ela roda dentro de um `prisma.$transaction` que, em uma única transação:

1. atualiza `orders.status`;
2. insere uma linha em `order_status_history`;
3. debita ou repõe `products.stockQuantity`, conforme `shouldDebitStock` e `shouldReplenishStock` (`src/modules/orders/order.status.ts`).

A transação já é pesada ([09:04] Bruno). A notificação precisa de duas garantias ao mesmo tempo:

- não atrasar nem derrubar a mudança de status quando o cliente estiver lento ou fora do ar ([09:04] Bruno);
- não perder evento: "não pode ter caso de status mudar e evento não sair" ([09:40] Bruno).

A aplicação não tem hoje nenhuma fila, broker ou mecanismo de eventos. O time é pequeno ([09:07] Diego).

## Decisão

Adotar o **padrão Transactional Outbox** numa tabela `webhook_outbox` no **mesmo MySQL** da aplicação ([09:06] Diego, decidido em [09:08] Larissa):

- O evento é gravado na `webhook_outbox` **dentro da mesma transação** de `changeStatus`. Se a transação principal faz commit, o evento existe; se faz rollback, o evento some junto ([09:06] Diego).
- Se a inserção na outbox falhar, a mudança de status inteira faz rollback ([09:40] Bruno, [09:41] Diego).
- A outbox tem índices em `status` e `created_at` ([09:08] Diego). Os estados do evento são pendente, processando, falhou e entregue ([09:08] Diego).
- O envio HTTP é feito por um worker separado, que lê a outbox ([ADR-002](ADR-002-worker-separado-em-polling.md)).
- Arquivar as linhas entregues (cerca de 30 dias) **fica fora do escopo** desta feature ([09:08] Diego).

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| **Disparo HTTP síncrono dentro de `changeStatus`** | Um cliente lento trava a mudança de status dos outros pedidos. E, com o cliente fora do ar, não há o que fazer: não dá para dar rollback na mudança de status ([09:04] Bruno; "síncrono está fora de questão", [09:06] Diego). |
| **Redis Streams / Redis Cluster** | Exige subir e operar infraestrutura nova. Para um time pequeno, é overengineering ([09:07] Larissa, [09:07] Diego). |

## Consequências

**Positivas**

- Atomicidade entre a mudança de status e o registro do evento, sem coordenação distribuída ([09:06] Diego).
- Nenhuma infraestrutura nova: mesmo banco e mesmo Prisma ([09:07] Diego).
- A latência de `PATCH /orders/:id/status` não depende da disponibilidade do cliente.

**Negativas**

- Cada mudança de status grava uma linha a mais (uma por webhook interessado; ver [ADR-007](ADR-007-payload-snapshot-e-filtro-na-insercao.md)) dentro de uma transação que já é pesada.
- A tabela cresce sem parar até existir a rotina de arquivamento, que ficou fora do escopo ([09:08] Diego).
- A entrega passa a ser assíncrona, com latência mínima igual ao intervalo de polling ([ADR-002](ADR-002-worker-separado-em-polling.md)).

**Trade-off explícito:** aceitamos acoplar o envio de eventos ao banco transacional (carga extra no MySQL e crescimento da tabela) em troca de consistência garantida sem nenhuma infraestrutura nova.
