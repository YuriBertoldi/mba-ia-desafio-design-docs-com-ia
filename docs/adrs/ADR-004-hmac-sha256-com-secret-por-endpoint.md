# ADR-004 — Autenticação HMAC-SHA256 com secret por endpoint e rotação com carência de 24h

- **Status:** Aceito, com revisão de segurança obrigatória antes do deploy ([09:46] Sofia)
- **Data da decisão:** reunião técnica de quinta-feira, [09:19]–[09:23]
- **Decisores:** Sofia (Segurança), Larissa, Bruno, Diego
- **Documentos relacionados:** [RFC](../RFC.md) · [FDD §5.6 e §5.7](../FDD.md#57-requisição-enviada-ao-cliente-outbound) · [ADR-005](ADR-005-at-least-once-com-x-event-id.md)

## Contexto

Os eventos carregam dados de pedidos e saem para endpoints fora da nossa infraestrutura. O cliente precisa conseguir verificar duas coisas ([09:19] Sofia):

- que a requisição veio de nós;
- que o payload não foi adulterado no caminho.

Clientes já vazaram secrets em logs de aplicação ([09:22] Diego).

## Decisão

1. **Assinatura HMAC-SHA256 sobre o corpo do request**, enviada no header `X-Signature`. O cliente valida do lado dele ([09:20] Sofia, [09:20] Sofia, decidido em [09:22] Sofia).
2. **Secret única por endpoint de webhook**, nunca uma secret global da plataforma ([09:21] Sofia). A configuração do webhook guarda url, secret, `customer_id` e estado ativo ([09:21] Bruno, [09:21] Sofia).
3. **A secret é gerada pela plataforma** e devolvida na criação do webhook ([09:31] Marcos).
4. **Rotação via API.** Quando o cliente pede uma nova secret, a anterior continua válida em paralelo por **24 h**, e depois disso deixa de valer ([09:21] Sofia).
5. **TLS obrigatório:** a URL precisa ser `https`. Uma URL `http` é recusada com erro de validação. Para a Sofia, isso é validação de schema, não uma decisão arquitetural separada ([09:23] Sofia).
6. A geração e o uso da secret passam por **revisão de segurança da Sofia** (pelo menos 2 dias úteis antes do deploy) ([09:46] Sofia).

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| **Secret global da plataforma** | Se vazar uma, vaza tudo ([09:21] Sofia). |
| **Rotação com corte imediato, sem carência** | Não dá tempo de o cliente migrar os sistemas dele ([09:21] Sofia). |
| **Sem assinatura, confiando só no TLS** | O TLS protege o transporte, mas não prova ao cliente que fomos nós que enviamos ([09:19] Sofia). Alternativa plausível, não discutida explicitamente. |

## Consequências

**Positivas**

- Usa o padrão de mercado: todo cliente sério tem biblioteca de HMAC-SHA256 ([09:20] Sofia).
- Um vazamento fica restrito a um único endpoint.
- A rotação com carência permite trocar a secret sem perder entregas.

**Negativas**

- A plataforma precisa guardar a secret de um jeito **recuperável**, porque precisa dela para assinar. Não dá para guardar só um hash, como é feito com `passwordHash` em `prisma/schema.prisma`. Isso aumenta o impacto de um vazamento do banco. Como guardar a secret é assunto da revisão de segurança ([09:46] Sofia) e está registrado no [RFC](../RFC.md) como questão em aberto.
- Durante a carência de 24 h existem duas secrets válidas, e o formato de assinatura precisa acomodar as duas (ver RFC, questão Q4).
- O `X-Timestamp` ([09:44] Diego) não faz parte do que é assinado, porque a assinatura é só sobre o corpo ([09:22] Sofia). A proteção contra replay attack do lado do cliente fica parcial (ver RFC, questão Q5).
- Logs não podem expor a secret: é preciso estender o `redact` do logger em `src/shared/logger/index.ts`.

**Trade-off explícito:** aceitamos a complexidade de guardar secrets recuperáveis e manter duas secrets durante a carência, em troca de autenticidade e integridade verificáveis pelo cliente, com impacto limitado em caso de vazamento.
