---
name: "#1 · RAG ou grafo de conhecimento? Depende do modelo que roda por trás"
tipo: post
plataforma: LinkedIn
pilar: P1 · Evidência
formato: 1 · resultado de experimento / teaser de artigo
pergunta: Como sei se o meu benchmark está me enganando?
fonte: "[[tfm-chatbot-arquitetura]]"
data_alvo: 2026-09-22
status: publicado
publicado_em: 2026-09-24
url_publicado: "https://www.linkedin.com/feed/update/urn:li:activity:7508957361680797696/"
aval: nenhum
artigo_ancora: "[[2026-09-19_rag-vs-grafo]] — sai na sexta 19/09, antes deste"
gates: "1 ✓ · 2 ✓ · 3 ✓ · 4 ✓ · checar_post.py ✓ (1.224 caracteres, 0 erro, 0 aviso)"
---

# Post — LinkedIn

> **Texto puro, sem Markdown e sem quebra de linha dentro do parágrafo.** O
> LinkedIn não renderiza `**`, `` ` `` nem `#`, e toda quebra do arquivo vira
> quebra literal no post. Copie o bloco abaixo como está.

```text
RAG ou grafo de conhecimento? A resposta depende do modelo que roda por trás.

Comparei os dois em 2.160 respostas, com uma regra dura: só a camada de conhecimento podia variar. Mesmo modelo, mesma temperatura, mesmo prompt. 120 perguntas com gabarito, três famílias de modelo, três repetições.

→ Com dois dos três modelos, o RAG ficou à frente.
→ Com o terceiro, o grafo venceu, e foi a única diferença estatisticamente significativa do experimento inteiro (p < 0,001).
→ O painel de três juízes preferiu o RAG nos três.

O vencedor muda conforme o modelo. E o incômodo não é esse.

Se eu tivesse rodado com um modelo só, como faz quase todo benchmark que a gente lê, teria publicado uma conclusão confiante e errada. Com intervalo de confiança e tudo. Nada no resultado apontaria para isso.

A medição não falha. Ela responde com segurança a uma pergunta mais estreita do que a que você fez.

Ressalva honesta: o ecossistema é sintético e o gabarito é meu. Comprei controle e reprodutibilidade, paguei em validade externa.

Artigo completo, com método, tabelas e as cinco limitações, no primeiro comentário.

Com quantos modelos vocês testaram antes de decidir a arquitetura de recuperação?

#RAG #GraphRAG #LLMEvaluation
```

## Imagem do post

`img/2026-09-22_rag-vs-grafo-fluxo.png` — 2400×2600 (1200×1300 a 2x), o desenho
do método: uma pergunta, dois enfoques, duas respostas sob a mesma constante, dois
níveis de avaliação.

**Alt text** (o LinkedIn tem campo próprio, e ele é obrigatório aqui):

```text
Diagrama do método do experimento. Uma pergunta do banco, com resposta esperada e fontes, se divide em dois caminhos: RAG, que recupera os trechos de documentação mais parecidos, e grafo, que recupera as entidades e a vizinhança delas. Cada caminho produz uma resposta com o mesmo modelo, a mesma temperatura e o mesmo prompt. As duas respostas passam pelos dois níveis de avaliação: heurístico por similaridade léxica e painel de três juízes com métrica cross-family. No rodapé: 18 execuções, 2.160 respostas, 6.480 julgamentos.
```

**É o fluxo do método, não o resultado.** A Figura 1 pendente na lista abaixo é
outra coisa: o gráfico de taxa de acerto por modelo, que é o que carrega o
argumento da inversão. As duas podem sair juntas num carrossel.

Para regerar depois de editar o HTML ao lado:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless \
  --disable-gpu --hide-scrollbars --force-device-scale-factor=2 \
  --default-background-color=fbfcfb --window-size=1200,1300 \
  --screenshot=memory/conteudo/posts/img/2026-09-22_rag-vs-grafo-fluxo.png \
  "file://$PWD/memory/conteudo/posts/img/2026-09-22_rag-vs-grafo-fluxo.html"
```

O sistema visual é o mesmo da capa do artigo: fundo `#fbfcfb`, verde `#2f6f5e` e
`#0f3d31`, traço `#dfe9e4`, Instrument Sans com IBM Plex Mono nos rótulos. A
proporção é quase quadrada de propósito: fluxo horizontal de cinco blocos não se
lê no celular, que é onde o post vai ser aberto.

## Hashtags

Três no fim do post, que é o teto da skill. **Sem acento** — hashtag acentuada
divide a indexação com a versão sem acento e nenhuma das duas acumula.

```text
#RAG #GraphRAG #LLMEvaluation
```

Por que estas, e não outras:

| Hashtag | O que ela faz aqui |
|---|---|
| `#RAG` | É o termo que a pessoa certa segue. Alto volume, mas é o assunto literal do post |
| `#GraphRAG` | Volume baixo e público certeiro — é para onde a conclusão do artigo aponta, e quem segue isso está construindo |
| `#LLMEvaluation` | O diferencial do trabalho não é a comparação, é o desenho da avaliação. É a tag que atrai quem discute método |

**Descartadas, e o motivo:** `#IA` e `#InteligenciaArtificial` são genéricas
demais para trazer alguém que importe; `#KnowledgeGraph` é boa, mas disputa a
mesma vaga de `#GraphRAG` e traz mais público de ontologia que de LLM;
`#Benchmark` é ambígua fora do contexto.

**Variante inline**, se quiser as tags dentro do texto em vez de empilhadas no
fim — no máximo duas, trocando a palavra pela hashtag:

```text
Comparei os dois em 2.160 respostas… → "Comparei #RAG e grafo em 2.160 respostas"
…é para onde a conclusão aponta      → "a direção óbvia é #GraphRAG"
```

## Primeiro comentário

```text
O artigo com o desenho experimental inteiro, os p-valores, os parâmetros dos dois enfoques e as limitações: [LINK]

Saiu do meu trabalho final no máster em IA aplicada na Universidad Europea de Madrid, orientado pelo Dr. Jorge Moratalla Collado. Os modelos usados foram claude-sonnet-4-6, gpt-5.5 e grok-build-0.1.
```

## Gancho alternativo

Se o primeiro não performar, o mesmo post com esta abertura:

```text
Montei um benchmark para escolher entre RAG e grafo de conhecimento. Ele respondeu uma pergunta mais estreita do que a que eu fiz.
```

---

## Notas de produção

### Quarta passada — 24/09: cortado para a faixa curta

1.643 → **1.224 caracteres**. A skill trata 500–1.300 como "curto", e o post
estava fora dela desde a terceira passada, que já o havia derrubado de 2.152.

O que saiu, e por que cada corte é seguro:

| Cortado | Por que podia sair |
|---|---|
| O parágrafo de contexto ("Queria saber qual das duas especializa melhor um assistente técnico…") | O gancho já diz do que se trata. Contexto antes do achado é o que a skill chama de abrir com contexto |
| A recomendação prática ("rode com mais de uma família de modelo, custa uma tarde") | Virou implícita na pergunta final, que faz o mesmo trabalho e gera comentário |
| "A parte que me incomodou não é essa" | Encurtado para "E o incômodo não é esse" — mesma virada, uma linha a menos |

**Nada de número saiu.** Os três achados, o p < 0,001 e a ressalva de validade
externa continuam inteiros: são eles que separam este post do resto do feed.

### O que a terceira passada corrigiu

A versão anterior passou nos quatro gates e **teria saído quebrada no LinkedIn.**
Achado pelo `checar_post.py` da skill `post-curto-linkedin`:

| Problema | Efeito |
|---|---|
| **Quebra de linha em 80 colunas** | Cada quebra do arquivo é literal no LinkedIn. O post sairia partido no meio das frases |
| **`**negrito**` em Markdown** | O LinkedIn não renderiza. Os asteriscos apareceriam à mostra, quatro vezes |
| 2.152 caracteres | Fora da faixa do formato. Agora ~1.700 |

Nenhum dos quatro gates pegava isso — eles não sabiam que o LinkedIn não tem
Markdown. **A lição entrou no gate 3**, e o verificador virou obrigatório.

### A estrutura agora é o formato 1

"Resultado de experimento / teaser de artigo", da skill `post-curto-linkedin`:
gancho → como medi em uma frase → três achados com `→` → leitura prática →
limitação honesta → chamada para o artigo.

Os três achados em `→` são mais escaneáveis no celular do que os mesmos números
em prosa, que era como estava.

### Antes de publicar

1. **ART‑1 publicado na sexta, 19/09.** Sem ele não há link para o primeiro
   comentário. É o gargalo real deste post.
2. **Figura 1 com rótulo em PT-BR** — taxa de acerto por modelo e enfoque. É o
   gráfico da inversão; carrega o argumento sozinho.
3. **Não citar o repositório do dataset** — é privado.
4. **Rodar o verificador na versão final**, depois de qualquer edição manual:
   ```bash
   python3 .claude/skills/post-curto-linkedin/scripts/checar_post.py post.txt
   ```

### O que ficou de fora, e onde está

| Achado | Peça |
|---|---|
| O modelo pesa mais que a estratégia | **#4** (13/10) |
| Autopreferência do juiz e discordância entre métricas | **#7** (03/11) |
| Os modos de falha de cada enfoque | **#10** (01/12) |
| Latência, custo e a definição de sucesso ampla | só no artigo |

### Se perguntarem

- *"Quais modelos?"* — `claude-sonnet-4-6`, `gpt-5.5` e `grok-build-0.1`, e eles
  estão no primeiro comentário. O post os mantém como "três famílias" só por
  espaço; **se você quiser nomeá-los no corpo, cabe** — custa uma linha e torna o
  gancho mais concreto.
- *"Sintético não invalida tudo?"* — não invalida a inversão de sinal, que é o
  achado deste post: os três modelos viram exatamente o mesmo dataset. Invalida
  generalizar os valores absolutos, e por isso a ressalva está no corpo.
- *"E GraphRAG?"* — é a continuação que o trabalho propõe, e é o assunto do #10.
- *"Quem orientou?"* — Dr. Jorge Moratalla Collado, creditado no primeiro
  comentário e no rodapé do artigo.
