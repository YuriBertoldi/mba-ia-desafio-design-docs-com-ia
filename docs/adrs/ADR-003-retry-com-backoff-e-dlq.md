# ADR-003 — Retry com backoff exponencial fixo e DLQ em tabela separada

- **Status:** Aceito
- **Data da decisão:** reunião técnica de quinta-feira, [09:15]–[09:19] e [09:36]
- **Decisores:** Larissa, Diego, Bruno, Marcos; Sofia definiu a permissão do replay
- **Documentos relacionados:** [RFC](../RFC.md) · [FDD §4.3 e §4.4](../FDD.md#43-retry-com-backoff) · [ADR-001](ADR-001-outbox-no-mysql.md)

## Contexto

O endpoint do cliente pode estar fora do ar. Já houve cliente com duas horas de indisponibilidade em manutenção planejada ([09:16] Diego). Precisamos decidir:

- quantas vezes retentar e com que intervalo;
- o que fazer com um evento que nunca é entregue;
- como reprocessar esse evento.

## Decisão

1. **Backoff exponencial com progressão fixa: 1 min, 5 min, 30 min, 2 h e 12 h.** São cinco tentativas no total. Entre a primeira falha e a última tentativa passam quase 15 horas ([09:17] Diego, decidido em [09:17] Larissa).
2. **Esgotadas as tentativas, a falha é permanente** e o evento vai para a **DLQ, numa tabela separada `webhook_dead_letter`**, com o payload, o motivo da falha e o timestamp ([09:18] Diego).
3. **Timeout por chamada de 10 s.** Sem resposta nesse prazo, a tentativa conta como falha e o evento é marcado para retry ([09:42] Diego).
4. **Reprocessamento manual via endpoint admin** `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente ([09:18] Diego, [09:35] Diego).
5. **O replay exige role `ADMIN`**, reaproveitando o `requireRole` de `src/middlewares/auth.middleware.ts` ([09:36] Sofia, [09:36] Larissa). O replay registra quem o executou, para auditoria ([09:36] Sofia).

> **Ponto de leitura (ver RFC, questão Q3):** a reunião fala em "5 tentativas" e lista **5 intervalos**. Este pacote interpreta como **1 envio inicial + 5 retentativas**, uma em cada intervalo. É a única leitura compatível com "quase 15 horas entre primeira falha e última tentativa" ([09:17] Diego). A interpretação precisa ser confirmada na revisão do RFC.

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| **Retry indefinido com backoff** | Se o cliente sumiu, o evento fica pendurado para sempre ([09:15] Diego). |
| **3 tentativas** ("mais agressivo") | Uma indisponibilidade de manhã esgotaria as tentativas em cerca de 30 minutos. Não cobre manutenções de 2 h que já aconteceram ([09:16] Bruno propôs; [09:16] Diego rejeitou). |
| **Marcar `failed` na própria outbox, sem tabela separada** | A tabela separada deixa a leitura da outbox mais limpa e serve de evidência para debug e reprocessamento ([09:18] Diego). |
| **Replay liberado para qualquer usuário autenticado** | Mexer na fila de entrega "não é coisa de operador" ([09:36] Sofia). |

## Consequências

**Positivas**

- Cobre indisponibilidades de até cerca de 15 h ([09:17] Diego). Para o PM, uma queda maior é problema do próprio cliente ([09:17] Marcos).
- Os eventos com falha permanente ficam guardados e auditáveis, e podem ser reprocessados sem SQL manual.
- Progressão fixa: o comportamento é previsível e fácil de testar.

**Negativas**

- Um evento pode chegar até cerca de 15 h atrasado, sem aviso proativo ao cliente. O aviso por e-mail ficou para uma fase futura ([09:37] Larissa).
- O replay é manual e depende de um ADMIN agir.
- Retentar aumenta a chance de entrega duplicada, que é coberta pelo [ADR-005](ADR-005-at-least-once-com-x-event-id.md).

**Trade-off explícito:** priorizamos uma janela longa de recuperação automática e eventos que nunca se perdem, com custo de atraso no pior caso e de operação manual da DLQ.
