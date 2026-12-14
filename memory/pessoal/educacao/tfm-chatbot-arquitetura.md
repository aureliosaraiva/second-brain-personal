---
name: TFM — Chatbot para gestão do conhecimento de arquitetura de software
tipo: trabalho acadêmico
instituicao: Universidad Europea de Madrid
idioma: espanhol
versao_lida: V5 (aba do Google Doc, 70.642 caracteres)
fonte: https://docs.google.com/document/d/1CmuwiDpgPrevyJEC1PJjFBUiR2toHVzRAdKpB74F1s4
created: 2026-09-15
---

# TFM — Chatbot para la gestión del conocimiento de la arquitectura de software

Trabalho final do [[master-ia-universidad-europea]]. Título completo:
_"Chatbot para la gestión del conocimiento de la arquitectura de software en una
empresa: evaluación comparativa de estrategias de especialización de un asistente
técnico"_. Dirigido por **Dr. Jorge Moratalla Collado**. Escuela de Arquitectura,
Ingeniería y Diseño.

**O documento tem quatro abas** — `v2`, `v3`, `V4` e `V5`. A **V5 é a versão
corrente**; as outras são estágios anteriores e divergem em conteúdo (a `v2`
ainda tem seções `TODO` e cita outro diretor). Qualquer leitura futura tem de
escolher a aba explicitamente — `docs read` sem parâmetro devolve a `v2`.

## A pergunta de pesquisa

Duas estratégias para especializar um assistente LLM sobre o domínio de
arquitetura de uma empresa:

- **não estruturada (RAG)** — recupera contexto de documentação textual;
- **estruturada (grafo de conhecimento)** — consulta relações tipadas.

Qual ganha, e em que condições? **A resposta medida é: nenhuma, em absoluto.**

## O desenho experimental

O princípio que sustenta tudo: **só a camada de conhecimento varia**. Modelo,
temperatura, prompts, contrato de resposta e avaliação são constantes — senão a
comparação não mede o que diz medir.

| Peça | O que é |
|---|---|
| Domínio | **CredityFlow**, fintech de crédito com garantia **sintética** — 52 microsserviços, 64 eventos, 41 bancos, 201 nós / 669 arestas, 117 documentos |
| Banco de perguntas | **120**, rotuladas por categoria, dificuldade e tipo de conhecimento, com resposta esperada e fontes |
| Matriz | 2 enfoques × 3 modelos geradores × 3 repetições = **18 runs, 2.160 respostas** |
| Geradores | `claude-sonnet-4-6`, `gpt-5.5`, `grok-build-0.1` — três famílias (Anthropic, OpenAI, xAI) |
| Avaliação | Nível 1 heurístico (léxico, determinista) + Nível 2 painel de 3 juízes LLM, métrica **cross-family** |
| Estatística | McNemar pareado, Wilson, bootstrap 5.000, kappa de Cohen |
| Stack | Python 3.12 + uv, Qdrant, NetworkX, BAAI/bge-small-en-v1.5 local, Pydantic v2, FastAPI, Streamlit, Typer, ruff, pytest ≥ 90% |

### Onde o dataset vive, e o problema que isso cria

O repositório é `github.com/aureliosaraiva/TFM_UE_DATASET` e **é privado** —
confirmado em 15/09/2026. O clone local fica em `~/projects/TFM_EU_DATASET`
(atenção: o diretório é `TFM_EU`, o remote é `TFM_UE`). O código do experimento
está num repositório irmão, `~/projects/TFM`, que o próprio README declara não
distribuído.

**A referência [29] da memória aponta para esse repo privado como _"En línea.
Disponible en"_.** O tribunal não consegue abrir. Ou o repositório é tornado
público antes da defesa, ou a referência precisa mudar de forma — e isso é
anterior a qualquer decisão sobre publicar conteúdo derivado.

Os resultados reais estão em `results/matrix/`: `compare.md`, `matrix.csv`,
`by_question.csv` (444 KB, resposta a resposta) e um diretório por célula da
matriz com `report.md`.

## Os resultados, em números

**Taxa de acerto estrita** (só acerto pleno), n = 360 por célula. Conferido
contra `results/matrix/compare.md` em 15/09/2026 — os números da memória batem
com os artefatos:

| Gerador | Estruturado | RAG | McNemar p |
|---|---|---|---|
| claude-sonnet-4-6 | 0,200 | 0,225 | 0,380 — empate |
| gpt-5.5 | 0,361 | 0,417 | 0,103 — tendência RAG |
| grok-build-0.1 | **0,411** | 0,294 | **0,000** — grafo vence |

**Painel de juízes** (0–3, cross-family): o RAG fica acima do grafo **nas três
famílias**, inclusive no grok, onde a heurística dava vantagem ao grafo. Melhor
célula: `Unstructured / gpt-5.5`, média 2,45.

**Latência e custo:** o RAG é 12–20% mais rápido em todos os modelos. O custo
inverte conforme o modelo — o grafo é mais barato com gpt-5.5 e grok, mais caro
com claude.

## Os cinco achados que valem além do TFM

1. **A escolha do modelo gerador pesa mais na qualidade do que a estratégia de
   recuperação.** Ir de `claude-sonnet-4-6` para `gpt-5.5` melhora mais do que
   trocar de enfoque dentro do mesmo modelo. Isso rebaixa "RAG ou grafo?" a uma
   decisão **secundária** — e é o achado transversal do trabalho.
2. **O sinal inverte conforme a definição de sucesso.** Na definição estrita o
   grafo ganha com grok; na definição ampla (acerto + parcial) o RAG passa a
   vencer com significância em claude e gpt. Ou seja: **a virtude do RAG é reduzir
   a falha rotunda, não aumentar o acerto pleno.**
3. **Métrica léxica e juiz LLM discordam, e a discordância é informação.** A
   célula `Structured / claude` tem 0,200 de acerto estrito e 2,13/3 no painel. A
   Q016 tem similaridade léxica 0,25, é classificada como incorreta e recebe
   2,88/3 dos juízes. Sem triangular os dois níveis, a conclusão é falsa nos dois
   sentidos.
4. **Painel de juízes de famílias distintas existe para matar autopreferência.**
   Um modelo avalia melhor as próprias saídas. A métrica cross-family exclui o
   juiz da família do gerador — e a diferença para o painel completo ficou abaixo
   de 0,1, o que é o resultado que se quer (o viés estava controlado, não ausente).
   Acordo entre juízes é só **moderado**: kappa 0,09–0,56.
5. **Os modos de falha são estruturais, não aleatórios.** O grafo quebra em
   agregação global ("quantos times…" recupera só a vizinhança de dois serviços) e
   em atributo não modelado. O RAG **quase nunca erra rotundamente** — ele
   responde incompleto quando a recuperação foi parcial. São defeitos
   complementares, e é daí que sai a recomendação de arquitetura híbrida
   (GraphRAG).

## Limitações que o próprio trabalho declara

- Dataset **sintético**, com gabarito definido pelo próprio autor, sem usuário real.
- Utilidade prática e manutenibilidade **não foram medidas** — ficaram qualitativas.
- A implementação do grafo é **deliberadamente simples** (vizinhança de um salto,
  fuzzy matching 70/100), então parte da desvantagem dele pode ser da
  implementação, não do paradigma.
- Métrica heurística ainda não validada contra julgamento humano.
- 11 das 2.160 respostas (0,51%) foram erro de rede do provedor, não do sistema.

## Por que isto importa para o trabalho dele

O TFM é o experimento controlado da mesma pergunta que ele responde na prática na
Creditas: como dar acesso confiável ao conhecimento de arquitetura de um
ecossistema grande. Catálogo/Backstage, ADRs e AI Factory são as três pontas do
mesmo problema no mundo real, com dado não sintético e usuário de verdade.

É também a fonte primária do [[plano-linkedin]] — o material com número medido e
método defensável que ele tem para publicar.

## Uma coisa a verificar antes da defesa

No `compare.md`, a tabela **Lenient** repete as mesmas taxas da tabela **Strict**
(0,200 / 0,225 / 0,361 / 0,417 / 0,411 / 0,294) e muda apenas os p-valores. Se a
definição ampla conta acerto + parcial, as taxas deveriam ser **maiores** que as
estritas, não idênticas.

Ou a coluna de taxa do relatório sempre imprime a estrita — e aí é defeito de
apresentação, não de análise, porque o McNemar de fato roda sobre a definição
ampla —, ou as duas definições estão produzindo a mesma classificação. **A
memória afirma que sob a definição ampla "o sinal muda", e isso se apoia só nos
p-valores.** É exatamente o tipo de coisa que um examinador nota.
