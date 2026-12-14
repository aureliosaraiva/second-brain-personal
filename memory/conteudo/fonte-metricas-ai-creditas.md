---
name: Fonte das métricas de AI em engenharia — Creditas
tipo: mapa de fonte de dados
usado_por: "[[plano-linkedin]] pilar P2"
created: 2026-09-15
---

# De onde saem os números de AI em engenharia

> **Este arquivo está em `memory/conteudo/` porque é a fonte do pilar P2 do plano
> de conteúdo. O mapa canônico pertence a `memory/trabalho/`** — a sessão de hoje
> roda no perfil `pessoal` e o `profile-boundary.sh` barra a escrita lá, com
> razão. Mover numa sessão de trabalho.

## A tabela

Tudo que a Creditas sabe sobre PR — incluindo AI — está num lugar só:

| | |
|---|---|
| Workgroup | `growth-claude-cowork-69bbd6dd-workgroup` (Redshift Serverless) |
| Database | `growth_claude_cowork` |
| Schema · tabela | `eventsv2.creditas_pull_request_analyzer_actions_merged_v1` |
| Colunas | `payload`, `day`, `month`, `year` |
| Produtor | `Creditas/pull-request-analyzer` → Kafka `creditas.pull_request_analyzer.actions.merged_v1` → data lake |
| Schema Avro | `schemas/merged_v1.avsc` no repo, canônico em `Creditas/events` |
| Acesso | MCP do Redshift. Conexão direta existe, mas exige VPN |

**O evento é emitido no merge do PR, e só até o merge** — deploy não está aqui
(confirmado por ele ao Daniel Gonçalves em 19/08/2026). Lead time de deploy
precisaria vir do Datadog.

## As três armadilhas desta fonte

Cada uma delas invalida um número sem produzir erro nenhum.

1. **Só existe dado deste ano.** A série começa quando passaram a registrar
   informação de bot. Comparação "antes e depois da AI" que atravesse 2025 não
   tem de onde sair desta tabela.
2. **`payload` não é estruturado.** É um campo único, e é por isso que a análise
   consome muitas consultas — 19.307 num mês só de conta dele, medido pela
   Daniely em 26/06/2026. Quem for montar dashboard deveria materializar as
   colunas antes, não consultar cru.
3. **`reworkPercentage` foi corrigido em setembro/2026, e os valores anteriores
   não são comparáveis.** Isso está escrito no `docs/events.md` do repo em
   maiúsculas, e é o erro mais caro possível: plotar uma série contínua de junho
   a outubro produz um gráfico bonito e falso.

## A label de AI é determinística — e está contaminada

O `pull-request-analyzer` aplica a label **por regra**, a partir da proporção de
commits feitos com AI contra os humanos. Os valores conhecidos:

| Label | Sentido |
|---|---|
| `creditas:ai:assisted` | PR com assistência de AI |
| `creditas:ai:generated` | PR gerado por AI (a que o analyzer aplica) |
| `creditas:ai:autonomous` | PR inteiramente por AI, sem humano |

**O harness estava inserindo a label por conta própria, em quase todo PR, e
errando.** Apontado por ele em `#tech-ia-code-assist` em 09/09/2026; o Daniel
abriu card para remover. Enquanto essa remoção não entrar, **qualquer corte por
label mistura o rótulo determinístico do analyzer com o rótulo errado do
harness** — e o número sai inflado para o lado da AI.

É o primeiro sanity check a rodar antes de publicar qualquer percentual.

## As métricas que a tabela responde

Todas por PR merged, cortáveis por `org`, `repository`, `tribe`, `actor` e período.

| Pergunta | Campos |
|---|---|
| Quanto do que entra em produção tem AI? | `labels` contendo `creditas:ai:*`, sobre o total |
| A AI acelera o ciclo? | `firstCommitToMergeTime`, `openToMergeTime` (minutos) |
| A AI acelera a **revisão** ou só a escrita? | `openToReviewTime`, `reviewToMergeTime` |
| PR de AI é maior ou menor? | `additions`, `deletions`, `changedFiles`, `commits` |
| **Está gerando retrabalho?** | `reworkPercentage` (0–100; `-1` é ausência de medida, **não zero**) |
| Custa mais revisão humana? | `comments`, `reviewers` |
| O trabalho é planejado? | `task` (`creditas:task:planned` \| `unplanned` \| `emergency`) |
| Que tipo de mudança? | `kind`, `size` |

**`reworkPercentage` é a métrica que dá honestidade ao resto.** Lead time caindo
sozinho não prova nada — se o retrabalho subir junto, o ganho é aparente. É a
única métrica da tabela que mede a qualidade do que foi entregue, e é a que o
time de AI Factory SD escolheu perseguir no fluxo com o harness.

**E ela mudou de nome:** era "Rework Rate", virou **Code Churn**, porque o
cálculo implementado é o de churn da GitClear (linha de código, janela de 15
dias) e não o Rework Rate do DORA, que é outra conta. Chamar de rework rate num
post público é errar o termo na frente de quem conhece os dois.

## O loop do agente

`Creditas/creditas-ia-agent` — GitHub App e runtime que pega issue por label,
roda um agente autônomo via **OpenHands + AWS Bedrock** e abre PR. É esse o loop
cujo resultado desemboca na tabela acima, como PR merged com label de AI.

## A query de partida

`payload` é campo único; a extração abaixo assume texto JSON. Se a coluna for
`SUPER`, troque `json_extract_path_text(payload, 'x')` por `payload.x`.

```sql
-- Volume e ciclo por mês, quebrado por presença de label de AI.
-- Confirmar antes de usar: o harness já parou de aplicar label própria?
SELECT
    year, month,
    CASE
        WHEN json_extract_path_text(payload, 'labels') LIKE '%creditas:ai:autonomous%' THEN 'autonomo'
        WHEN json_extract_path_text(payload, 'labels') LIKE '%creditas:ai:generated%'  THEN 'gerado'
        WHEN json_extract_path_text(payload, 'labels') LIKE '%creditas:ai:assisted%'   THEN 'assistido'
        ELSE 'sem-ai'
    END                                                                  AS trilha,
    COUNT(*)                                                             AS prs,
    MEDIAN(json_extract_path_text(payload, 'openToMergeTime')::int)      AS mediana_open_merge_min,
    MEDIAN(json_extract_path_text(payload, 'openToReviewTime')::int)
        FILTER (WHERE json_extract_path_text(payload, 'openToReviewTime')::int >= 0)
                                                                         AS mediana_open_review_min,
    MEDIAN(json_extract_path_text(payload, 'additions')::int)            AS mediana_linhas_add,
    AVG(json_extract_path_text(payload, 'reworkPercentage')::int)
        FILTER (WHERE json_extract_path_text(payload, 'reworkPercentage')::int >= 0)
                                                                         AS code_churn_medio,
    SUM(CASE WHEN json_extract_path_text(payload, 'reworkPercentage')::int = -1 THEN 1 ELSE 0 END)
                                                                         AS churn_nao_medido
FROM eventsv2.creditas_pull_request_analyzer_actions_merged_v1
GROUP BY 1, 2, 3
ORDER BY 1, 2, 3;
```

**Três cuidados embutidos na query, e os três importam:**

- `-1` é excluído da média de churn e **contado à parte**. Tratá-lo como zero
  puxa a média para baixo exatamente nos PRs que não puderam ser medidos.
- O mesmo para `openToReviewTime`: `-1` significa "não houve review", não
  "review instantâneo".
- A trilha é resolvida em cascata, do mais autônomo ao menos — um PR pode
  carregar mais de uma label, e `LIKE` sem ordem contaria duas vezes.

E um corte que a query **não** faz de propósito: `AND year = 2026`. Como só há
dado deste ano, o filtro esconderia o dia em que a série ganhar história.

## Quem sabe mais

- `#foundation-devex-metrics` — onde a correção do churn foi discutida
- `#ai-factory-sd` — o loop do agente
- `#tech-data-platform` — credenciais e acesso
- Daniel Gonçalves conduziu a correção do cálculo; Igor Oliveira pediu o
  dashboard de produtividade de bot em 17/08/2026 e pode já ter avançado
