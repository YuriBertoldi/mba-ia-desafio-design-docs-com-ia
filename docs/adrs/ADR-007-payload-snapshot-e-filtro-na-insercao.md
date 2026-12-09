# ADR-007 — Payload enxuto renderizado como snapshot na inserção, com filtro de eventos na inserção

- **Status:** Aceito
- **Data da decisão:** reunião técnica de quinta-feira, [09:33]–[09:34], [09:43]–[09:45] e [09:51]–[09:52]
- **Decisores:** Larissa, Diego, Bruno, Marcos, Sofia
- **Documentos relacionados:** [FDD §4.1 e §5.7](../FDD.md#41-criação-do-evento-na-outbox) · [ADR-001](ADR-001-outbox-no-mysql.md)

## Contexto

Três decisões secundárias mudam o desenho da outbox:

- **O que o evento contém.** O `Order` em `prisma/schema.prisma` tem itens (`OrderItem`), cliente e histórico. Mandar tudo infla o payload.
- **Quando renderizar o payload.** Se ele for montado só na hora do envio, um pedido alterado entre a mudança de status e o envio produziria um evento que não representa o momento da mudança ([09:52] Larissa).
- **Onde aplicar o filtro de eventos.** Cada webhook escolhe os status que quer ouvir ([09:33] Marcos).

## Decisão

1. **Filtro na inserção.** Em `changeStatus`, só gravamos na outbox os eventos para webhooks ativos do cliente cujo filtro inclui o `to_status`. Se nenhum webhook quer aquele status, nada é gravado ([09:34] Bruno; Diego concordou em [09:34]).
2. **Uma linha de outbox por webhook interessado.** Cada endpoint tem sua própria contagem de tentativas, próximo envio e DLQ. Este pacote decidiu assim para conciliar o filtro por endpoint ([09:33] Bruno) com o header `X-Webhook-Id` ([09:44] Sofia). Quando a mesma mudança de status interessa a mais de um endpoint, as linhas compartilham o mesmo `event_id`: o evento é um só, e o `X-Webhook-Id` diz qual cadastro recebeu ([09:25] Diego, [09:44] Sofia).
3. **Snapshot na inserção.** O payload é renderizado e gravado na outbox na hora da inserção e nunca é recalculado ([09:52] Larissa, [09:52] Diego, [09:52] Bruno).
4. **Payload enxuto em JSON.** Campos: `event_id`, `event_type` (`"order.status_changed"`), `timestamp` (ISO 8601), `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e os campos básicos do pedido, como `total_cents`. **Os itens não vão** no payload; quem quiser detalhes consulta `GET /orders/:id` ([09:43] Diego, [09:44] Bruno).
5. **Limite de 64 KB por payload.** Acima disso, o evento não é enviado e é tratado como erro, nunca truncado ([09:23] Sofia, [09:24] Diego, [09:24] Larissa). Pela Larissa, é um requisito não funcional e não uma decisão arquitetural separada. Fica registrado aqui por mexer no formato do payload.

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| **Filtrar na hora do envio** | Grava linhas que nunca serão enviadas ([09:34] Bruno). |
| **Guardar só o `order_id` e renderizar no envio** | O evento passaria a refletir o pedido no momento do envio, e não no momento da mudança: "tem caso esquisito" ([09:52] Larissa). |
| **Incluir os itens do pedido no payload** | Infla o payload sem necessidade, já que o cliente pode chamar `GET /orders/:id` ([09:43] Diego). |
| **Truncar payloads grandes** | Um payload desse tamanho indica que algo está errado. Melhor errar do que entregar dados incompletos ([09:23] Sofia). |

## Consequências

**Positivas**

- O evento representa fielmente o momento da mudança, mesmo em retries e replays horas depois.
- O worker não consulta `orders` para montar payload, porque basta ler a outbox.
- A tabela não guarda eventos que ninguém vai receber.

**Negativas**

- O filtro na inserção usa a configuração de webhooks vigente no commit. Um webhook criado logo depois não recebe eventos anteriores.
- Uma linha por webhook multiplica as linhas quando o cliente tem vários endpoints.
- Payload sem itens: o cliente que precisa deles faz uma chamada extra, o que mantém parte do tráfego de `GET /orders/:id`.

**Trade-off explícito:** fidelidade histórica e payload pequeno, em troca de um pouco mais de armazenamento por endpoint e de uma chamada extra para quem precisa dos itens.
