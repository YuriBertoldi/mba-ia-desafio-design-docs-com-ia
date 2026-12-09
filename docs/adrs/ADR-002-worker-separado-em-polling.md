# ADR-002 — Worker em processo separado, lendo a outbox por polling de 2 segundos

- **Status:** Aceito
- **Data da decisão:** reunião técnica de quinta-feira, [09:10]–[09:13]
- **Decisores:** Larissa, Diego, Bruno; Marcos validou o requisito de latência
- **Documentos relacionados:** [RFC](../RFC.md) · [FDD §4.2](../FDD.md#42-processamento-pelo-worker) · [ADR-001](ADR-001-outbox-no-mysql.md)

## Contexto

Com a outbox ([ADR-001](ADR-001-outbox-no-mysql.md)), alguém precisa ler os eventos pendentes e fazer as chamadas HTTP. O requisito de produto é entregar em menos de 10 segundos: para os clientes, isso já é "tempo real" ([09:02] Marcos).

O MySQL não tem um mecanismo nativo de notificação para processos externos, como o `LISTEN/NOTIFY` do Postgres. Triggers só executam SQL ([09:09] Diego).

Hoje a aplicação tem um único entry point, `src/server.ts`. Ele sobe o Express, usa o `prisma` de `src/config/database.ts` e trata `SIGINT`/`SIGTERM` com `prisma.$disconnect()`.

## Decisão

1. **Polling em loop a cada 2 segundos.** A cada ciclo, o worker busca os eventos pendentes mais antigos em lote pequeno, processa e marca o resultado ([09:09] Diego, [09:08] Diego). A latência adicional no pior caso, de 2 s, foi aceita ([09:10] Larissa, [09:10] Marcos).
2. **Processo separado da API**, para que um restart da API não derrube o worker ([09:11] Diego). Haverá um novo entry point `src/worker.ts` **(novo)** e um script `npm run worker` ([09:11] Larissa). A lógica fica no módulo, em `src/modules/webhooks/webhook.worker.ts` **(novo)** ([09:28] Bruno).
3. **Mesmo banco, mesma stack, outra instância de `PrismaClient`.** O `PrismaClient` é por processo, então o worker cria a sua com a mesma `DATABASE_URL` ([09:11] Diego, [09:30] Bruno), reaproveitando `createPrismaClient()` de `src/config/database.ts`.
4. **Um único worker (single-worker).** A ordem de processamento segue o `created_at` da outbox. Isso dá ordenação implícita por `order_id`, e não ordenação global ([09:12] Diego, [09:13] Larissa).

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| **Trigger do banco para reagir na hora** | O MySQL não notifica processos externos. Seria preciso improvisar, como escrever em arquivo ou chamar um endpoint ([09:09] Diego, em resposta a [09:09] Bruno). |
| **Worker dentro do processo da API** | Se a API reinicia, o worker cai junto ([09:11] Diego). |
| **Vários workers em paralelo, com partição por `order_id` ou lock pessimista** | Adiada: "problema do futuro, não agora" ([09:13] Diego). Fica registrada como limitação conhecida ([09:13] Larissa). |

## Consequências

**Positivas**

- Atende com folga o requisito de menos de 10 s ([09:09] Diego).
- Sem dependência nova: o worker é só mais um processo Node com a mesma stack.
- Ordenação por pedido preservada enquanto houver um único worker ([09:12] Diego).

**Negativas**

- Consultas periódicas ao MySQL, mesmo quando não há eventos.
- Latência mínima de até 2 s por evento ([09:10] Larissa).
- Sem escala horizontal: dois workers em paralelo perdem a garantia de ordenação ([09:12] Diego).
- Mais um processo para implantar e monitorar.

**Trade-off explícito:** trocamos reatividade e escala horizontal por simplicidade operacional. Uma latência de até 2 s e um único consumidor bastam para o volume e o requisito atuais.
