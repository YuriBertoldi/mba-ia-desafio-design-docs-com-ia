# ADR-005 — Garantia at-least-once com `X-Event-Id` para deduplicação no cliente

- **Status:** Aceito
- **Data da decisão:** reunião técnica de quinta-feira, [09:24]–[09:26]
- **Decisores:** Diego, Larissa; Sofia levantou o ônus para o cliente; Marcos assumiu a comunicação
- **Documentos relacionados:** [RFC](../RFC.md) · [FDD §5.7](../FDD.md#57-requisição-enviada-ao-cliente-outbound) · [ADR-003](ADR-003-retry-com-backoff-e-dlq.md)

## Contexto

Com retry ([ADR-003](ADR-003-retry-com-backoff-e-dlq.md)), o mesmo evento pode ser enviado mais de uma vez. Isso acontece, por exemplo, quando o cliente processou o evento mas a resposta não chegou dentro do timeout de 10 s ([09:42] Diego), ou quando o worker reinicia no meio do envio. Precisamos definir que garantia de entrega oferecemos e como o cliente identifica duplicatas.

## Decisão

1. **A garantia é at-least-once.** O cliente pode receber o mesmo evento duas vezes e precisa estar preparado para isso ([09:24] Diego).
2. **Cada evento tem um `event_id` (UUID)**, gerado quando entra na outbox e enviado no header **`X-Event-Id`**. É único por evento, e o cliente deduplica por ele ([09:25] Diego, decidido em [09:26] Larissa).
3. O mesmo `event_id` é mantido em **todas as tentativas e no replay da DLQ** (consequência de "recoloca na outbox", [09:18] Diego). Assim, a deduplicação continua funcionando depois de um reprocessamento manual.
4. O PM vai documentar o comportamento em destaque no portal do desenvolvedor ([09:26] Marcos).

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| **Exactly-once** | Exigiria coordenação dos dois lados e fica muito mais complexo. O at-least-once com `event_id` resolve a grande maioria dos casos e é o padrão de mercado ([09:25] Diego). |
| **At-most-once (sem retry)** | Perderia eventos sempre que o cliente estivesse fora do ar. Contradiz a decisão de retry ([09:15] Diego). Alternativa plausível, não defendida na reunião. |

## Consequências

**Positivas**

- Nenhum evento confirmado na outbox se perde por falha de rede ou restart.
- Implementação simples do nosso lado: um UUID por evento, sem estado compartilhado com o cliente.
- O modelo é conhecido pelos integradores, porque Stripe e GitHub fazem assim ([09:25] Diego).

**Negativas**

- Transfere ao cliente a responsabilidade de deduplicar ([09:25] Sofia). Um cliente que não deduplicar pode processar a mesma mudança de status duas vezes.
- Exige documentação clara para o cliente ([09:26] Marcos).

**Trade-off explícito:** simplicidade e confiabilidade do nosso lado em troca de idempotência obrigatória do lado do cliente.
