# ADR-006 — Reuso dos padrões existentes do projeto no módulo de webhooks

- **Status:** Aceito
- **Data da decisão:** reunião técnica de quinta-feira, [09:27]–[09:30] e [09:36]
- **Decisores:** Larissa, Bruno, Diego
- **Documentos relacionados:** [RFC](../RFC.md) · [FDD §11 — Integração com o sistema existente](../FDD.md#11-integração-com-o-sistema-existente)

## Contexto

O código atual segue padrões bem definidos ([09:27] Bruno):

| Padrão | Onde está no código |
|---|---|
| Um módulo por domínio, com `controller`, `service`, `repository`, `routes` e `schemas` | `src/modules/orders/`, `src/modules/customers/` e outros |
| Hierarquia de erros com código estável | `AppError` em `src/shared/errors/app-error.ts`; subclasses como `InvalidStatusTransitionError` e `InsufficientStockError` em `src/shared/errors/http-errors.ts`, com códigos `INVALID_STATUS_TRANSITION` e `INSUFFICIENT_STOCK` |
| Tratamento central de erros | `errorMiddleware` em `src/middlewares/error.middleware.ts` (trata `AppError`, `ZodError` e erros conhecidos do Prisma) |
| Logger estruturado | Pino em `src/shared/logger/index.ts` |
| Validação de entrada | Schemas Zod mais `validate()` de `src/middlewares/validate.middleware.ts` |
| Autenticação e autorização | `authenticate` e `requireRole` em `src/middlewares/auth.middleware.ts` |
| Identificadores | UUID `CHAR(36)` em todos os modelos de `prisma/schema.prisma` |
| Montagem de dependências | `buildControllers()` em `src/app.ts` e `buildApiRouter()` em `src/routes/index.ts` |

Era preciso decidir se a feature segue esses padrões ou traz bibliotecas e convenções próprias, como uma lib de filas, outro logger ou outro formato de erro.

## Decisão

**Reuso máximo do que já existe** ([09:30] Larissa):

1. Novo módulo `src/modules/webhooks/` com a mesma estrutura dos demais ([09:27] Bruno). A lógica do worker fica nele, em `webhook.worker.ts` ([09:28] Bruno).
2. Erros do módulo como subclasses de `AppError` (ou das subclasses em `http-errors.ts`), **todos com o prefixo `WEBHOOK_`**, por exemplo `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL` e `WEBHOOK_SECRET_REQUIRED` ([09:28] Bruno, [09:29] Larissa).
3. Nenhum logger novo: o Pino serve à API e ao worker ([09:29] Bruno).
4. O `errorMiddleware` não muda. Os erros novos, por serem `AppError`, já saem no formato `{ error: { code, message, details } }` ([09:29] Bruno).
5. O replay da DLQ usa o `requireRole('ADMIN')` existente ([09:36] Larissa).
6. Novas tabelas usam UUID como chave primária, seguindo o resto do projeto ([09:51] Larissa).
7. O worker usa a mesma `DATABASE_URL`, mas com um `PrismaClient` próprio, criado por `createPrismaClient()` ([09:30] Bruno).

## Alternativas consideradas

| Alternativa | Por que foi descartada |
|---|---|
| **Biblioteca dedicada de filas ou workers, ou logger próprio para o worker** | "Não vamos botar nada novo" ([09:29] Bruno). Aumenta a superfície de manutenção sem ganho para este volume. Alternativa plausível, rejeitada de forma implícita. |
| **Id autoincremental na outbox** | Fugiria do padrão do projeto, em que "tudo é uuid" ([09:51] Larissa, em resposta a [09:51] Diego). |
| **Reutilizar o `PrismaClient` da API no worker** | Não é possível: o `PrismaClient` é por processo, e o worker é outro processo ([09:30] Bruno). |

## Consequências

**Positivas**

- Curva de aprendizado mínima: quem conhece `orders` entende `webhooks`.
- Respostas de erro idênticas às do resto da API, sem mudar o middleware.
- Nenhuma dependência nova para revisar, inclusive na revisão de segurança.

**Negativas**

- O `validate()` converte todo `ZodError` em `VALIDATION_ERROR` (`src/middlewares/validate.middleware.ts`). Uma regra que precise do código `WEBHOOK_INVALID_URL` não pode depender só do schema Zod; a solução está no [FDD §6](../FDD.md#6-matriz-de-erros).
- O projeto não tem biblioteca de métricas nem de tracing. A observabilidade do worker depende de logs estruturados e de consultas ao banco ([FDD §8](../FDD.md#8-observabilidade)).
- O `UserRole` só tem `ADMIN` e `OPERATOR`. Não existe usuário "do cliente" ligado a um `Customer`, o que limita a autorização por cliente (ver RFC, questão Q7).

**Trade-off explícito:** consistência com a base de código e zero dependências novas, em troca de aceitar as limitações dos padrões atuais: códigos de erro de validação genéricos e observabilidade baseada em logs.
