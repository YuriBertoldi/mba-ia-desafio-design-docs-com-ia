# Da Reunião ao Documento — Design Docs do Sistema de Webhooks

Entrega do desafio **"Da Reunião ao Documento: Design Docs Gerados por IA"** (MBA em Engenharia de Software com IA — Full Cycle). O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia#readme).

## Sobre o desafio

Uma empresa que opera um Order Management System (OMS) decidiu, numa reunião de 55 minutos, construir um **Sistema de Webhooks de Notificação de Pedidos**. A única coisa registrada foi a transcrição literal da call ([`TRANSCRICAO.md`](TRANSCRICAO.md)). A tarefa era transformar essa conversa, junto com o código Node.js/TypeScript existente (Express, Prisma, MySQL), num pacote de design docs que permita ao time começar a implementação: PRD, RFC, FDD, ADRs e um tracker de rastreabilidade.

A regra central é que **nada pode ser inventado**. Cada requisito, decisão e restrição precisa vir da transcrição ou do código. Isso vale também para o que **não** entra: a reunião descarta e adia várias ideias, e elas não podem aparecer como requisito. O código da aplicação não foi alterado; ele serviu só de contexto.

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
|---|---|
| **Claude Code** (app desktop, modelo Claude Opus 5.5) | Ferramenta principal. Leu o repositório inteiro e a transcrição, extraiu decisões, descartes e ambiguidades, e redigiu ADRs, RFC, FDD, PRD e tracker. |
| **Script de validação em Python, gerado pelo próprio Claude Code** | Revisor automático contra alucinação. Confere cada `[hh:mm] Nome` do tracker contra as falas reais da transcrição e cada caminho de código contra o repositório. Também mede a cobertura de IDs do tracker e valida links, âncoras e o formato dos ADRs. |

## Workflow adotado

A ordem seguiu a sugerida no enunciado, com uma etapa de extração antes de escrever:

1. **Fork e contexto.** Clonar o repositório base e fazer a IA ler a transcrição completa e os arquivos que a feature toca: `order.service.ts`, `order.status.ts`, a pasta `shared/errors`, os middlewares, o `schema.prisma`, o `app.ts`, as rotas, o `server.ts` e os testes.
2. **Extração dirigida.** Antes de qualquer documento, uma lista classificada da transcrição: decisão fechada, requisito, restrição, descartado, adiado e ambíguo. Cada item com o timestamp e o falante.
3. **ADRs primeiro.** Sete ADRs: as seis decisões principais e mais uma sobre o formato do payload e o filtro na inserção. Cada um com as alternativas citadas na reunião.
4. **RFC.** Consolida a proposta em nível de arquitetura, referencia os ADRs e concentra as alternativas descartadas e as questões em aberto.
5. **FDD.** O documento profundo, com fluxos, contratos, matriz de erros, modelo de dados e a seção "Integração com o sistema existente" apontando arquivos reais.
6. **PRD.** Consolidação de produto feita por último, já com as decisões técnicas fechadas.
7. **Tracker e validação automática.** Tracker montado varrendo os documentos prontos. O script de validação rodou depois de cada rodada de correção, até zerar os problemas.
8. **README** (este arquivo), escrito no fim.

**Como a interação com a IA foi organizada:**

- Cada documento foi pedido com um prompt específico para a "altura" dele: o RFC fala em decisão, o FDD em implementação.
- Todos os documentos usam IDs (`PRD-FR-01`, `FDD-CA-03`, `RFC-Q4`…), o que permite medir a cobertura do tracker de forma objetiva.
- O que não foi fechado na reunião mas é necessário para implementar está marcado como _(proposta)_ no FDD e aparece também como questão em aberto no RFC. Nada foi decidido em silêncio.

## Prompts customizados

**1. Extração dirigida da transcrição** (antes de qualquer documento)

```text
Leia TRANSCRICAO.md inteira. Não escreva nenhum documento ainda.
Produza uma lista onde cada item tem: [hh:mm] Falante, citação curta e uma classe:
  DECISÃO-FECHADA | REQUISITO-FUNCIONAL | REQUISITO-NÃO-FUNCIONAL | RESTRIÇÃO |
  DESCARTADO | ADIADO | AMBÍGUO
Regras:
- Diferencie quem PROPÔS de quem FECHOU a decisão (ex.: Diego sugere, Larissa decide).
- Se uma fala posterior corrige uma anterior, registre as duas e marque qual vale
  (ex.: customer_id "implícito do JWT" em [09:31] vs. "não vem do JWT" em [09:32]).
- Marque como AMBÍGUO tudo o que admite duas leituras, em vez de escolher uma.
- Liste separadamente o que foi descartado ou adiado. Isso NUNCA pode virar requisito.
```

**2. Integração com o código real** (antes do FDD)

```text
Para cada ponto da transcrição que toca o código existente, abra o arquivo citado e responda:
1. O arquivo existe? Qual o caminho exato?
2. O que a transcrição propõe é compatível com o código atual? Mostre o trecho.
3. Algum comportamento do código muda a forma de implementar a decisão?
   (ex.: middleware que reescreve erros, prefixo de rota, padrão de construtor)
Não cite nenhum arquivo que você não abriu. Arquivo a criar deve vir marcado como (novo).
```

**3. FDD na altura certa**

```text
Escreva docs/FDD.md com as seções obrigatórias do enunciado. O RFC já explica o "porquê";
o FDD é só o "como". Para cada endpoint: request e response de exemplo, headers e uma
tabela de status codes com os códigos de erro. Use apenas códigos WEBHOOK_* ou códigos
que já existem no projeto. Todo valor numérico (2s, 10s, 64KB, backoff, 100 entregas)
precisa citar [hh:mm] Falante. Se você precisar de um valor que a reunião não deu
(ex.: tamanho do lote), não invente número: marque como "a calibrar na implementação".
Se precisar de um comportamento que a reunião não decidiu, escreva _(proposta)_ e crie
a questão correspondente no RFC.
```

**4. Revisão anti-alucinação** (depois de cada rodada)

```text
Gere um script Python que valide o pacote:
- cada linha do TRACKER com Fonte=TRANSCRICAO deve ter "[hh:mm] Nome" que exista
  literalmente como início de fala na transcrição;
- cada linha com Fonte=CODIGO deve apontar para um arquivo que existe;
- todo ID declarado em PRD, FDD e RFC (PRD-FR-01, FDD-CA-03, RFC-Q4, ...) deve ter linha no tracker;
- todo caminho de código citado nos docs deve existir ou estar marcado como (novo);
- links e âncoras entre documentos devem resolver; cada ADR precisa das 5 seções MADR.
Rode e me mostre os problemas antes de corrigir.
```

## Iterações e ajustes

Foram **quatro ciclos principais**: extração, ADRs com RFC, FDD com PRD, e validação automática com correções. Os ajustes concretos foram estes:

1. **`customer_id` vindo do JWT.** Em [09:31], o Marcos diz que o `customer_id` é "implícito do JWT". Um minuto depois, Bruno e Larissa corrigem: o JWT é do operador, e o `customer_id` vem no body ou no path. Uma leitura linear teria registrado a versão errada. O prompt de extração passou a exigir que correções posteriores fossem marcadas, e o PRD-FR-02 registra a versão final.
2. **"5 tentativas" com 5 intervalos.** A reunião fala em 5 tentativas e lista 5 intervalos (1m/5m/30m/2h/12h). Isso dá 6 envios se o primeiro não conta como retentativa. A primeira versão escolheria uma leitura em silêncio. O ajuste foi adotar a única leitura compatível com "quase 15 horas entre primeira falha e última tentativa" e registrar a dúvida no RFC (Q3) para a Larissa confirmar.
3. **`WEBHOOK_INVALID_URL` nunca chegaria ao cliente.** A Sofia diz que a regra `https` "é só uma validação no schema Zod". Ao ler `src/middlewares/validate.middleware.ts`, apareceu que todo `ZodError` vira `VALIDATION_ERROR`, então o código `WEBHOOK_INVALID_URL` pedido pelo Bruno nunca seria devolvido. O FDD divide a regra: o Zod valida o formato e o service valida o protocolo. A explicação está na matriz de erros.
4. **Prefixo de rota.** A reunião fala em `GET /webhooks/:id/deliveries`, mas `src/app.ts` monta tudo em `/api/v1`. Os contratos do FDD usam `/api/v1/...` e explicam a diferença.
5. **Ordenação e retry.** A reunião garante ordenação "por `order_id`" com um único worker. Ninguém notou que um evento em retry de 1 minuto deixaria o evento seguinte do mesmo pedido passar na frente. O FDD propõe segurar o evento seguinte até o anterior sair e marca isso como _(proposta)_ (RFC Q8).
6. **Primeira rodada do script de validação.**
   - **16 menções a arquivos que ainda não existem** (`src/worker.ts` **(novo)**, `src/modules/webhooks/*` **(novo)**) sem a marca de arquivo novo. Um avaliador leria isso como "arquivo inexistente citado". Todas foram marcadas com **(novo)**.
   - **15 critérios de aceite sem linha no tracker** (cobertura de 85%). As linhas foram adicionadas, e a cobertura chegou a 100% dos IDs declarados.
7. **Falso positivo na checagem de citações inline.** A checagem acusou `[09:26] Diego`, que não existe. Era a regex juntando a linha de metadados `[09:24]–[09:26]` com o nome "Diego" da linha seguinte. Confirmado manualmente, sem alteração no documento.

**Resultado da validação final:**

- 240 linhas no tracker: 197 da transcrição (82%) e 43 do código;
- 100% dos IDs declarados cobertos;
- 0 timestamps inexistentes;
- 0 caminhos de código inexistentes;
- 0 links ou âncoras quebrados.

## Como navegar a entrega

Ordem de leitura sugerida, do "por quê" ao "como":

| # | Arquivo | O que responde |
|---|---|---|
| 1 | [`docs/PRD.md`](docs/PRD.md) | Por que e o quê: problema, escopo, fora de escopo, requisitos e métricas |
| 2 | [`docs/RFC.md`](docs/RFC.md) | A proposta técnica, as alternativas descartadas e as 9 questões em aberto |
| 3 | [`docs/adrs/`](docs/adrs/) | Cada decisão isolada, com contexto e trade-off: [001 Outbox](docs/adrs/ADR-001-outbox-no-mysql.md) · [002 Worker](docs/adrs/ADR-002-worker-separado-em-polling.md) · [003 Retry/DLQ](docs/adrs/ADR-003-retry-com-backoff-e-dlq.md) · [004 HMAC](docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) · [005 At-least-once](docs/adrs/ADR-005-at-least-once-com-x-event-id.md) · [006 Padrões do projeto](docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md) · [007 Payload](docs/adrs/ADR-007-payload-snapshot-e-filtro-na-insercao.md) |
| 4 | [`docs/FDD.md`](docs/FDD.md) | Como construir: fluxos, contratos, erros, observabilidade e integração com o código (§11) |
| 5 | [`docs/TRACKER.md`](docs/TRACKER.md) | De onde veio cada item (transcrição ou código) |

A transcrição original está em [`TRANSCRICAO.md`](TRANSCRICAO.md), sem alterações. O código em `src/`, `prisma/` e `tests/` também não foi modificado.
