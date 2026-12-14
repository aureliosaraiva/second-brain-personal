---
name: Plano de conteúdo — LinkedIn e Medium
periodo: 2026-09-22 a 2026-12-22 (13 semanas)
cadencia: 1 post por semana, terça, 13:00 Madrid / 08:00 BRT
idioma: português brasileiro
board: https://app.notion.com/p/405b2a540d104ad3a41a8bb1c52f6ca6
created: 2026-09-15
---

# Plano de conteúdo — AI como agente em engenharia

Um post por semana, terça-feira. **Teto, não meta** — semana sem post pronto é
semana sem post, não semana com post ruim.

O processo está na skill `criacao-de-conteudo`. Este arquivo diz **o quê**; a
skill diz **como**.

## A tese que costura tudo

> **Agente em engenharia não falha por falta de modelo. Falha por falta de
> contrato, de prova e de avaliação.**

## Post e artigo são duas peças, não uma

**A confusão que isto corrige:** tratar "post + artigo" como um item esconde que
são dois entregáveis, com textos diferentes, revisões diferentes e — o que mais
importa — **ordem obrigatória entre eles**.

| | Post | Artigo |
|---|---|---|
| Onde | LinkedIn | Medium |
| Tamanho | 250–450 palavras · teto de 3.000 caracteres | 1.500–2.500 palavras |
| O que é | **O argumento** | **A prova** |
| Entrega | uma afirmação e a consequência prática | tabela, método, limitação, como reproduzir |
| Quem lê | quem passa no feed | quem clicou porque o post convenceu |

**O artigo sai primeiro.** O link dele vai no primeiro comentário do post — se
não estiver publicado na terça, o post sai sem a prova. No board o artigo tem
`Data alvo` na **sexta anterior** e é pré-requisito explícito do post.

**Nem todo post tem artigo.** Três do trimestre têm. Os outros nove se bastam, e
forçar versão longa onde não há material é como se produz artigo que ninguém
termina.

## Os quatro pilares

| Pilar | A pergunta que ele responde | Fonte | Aval | Peças |
|---|---|---|---|---|
| **P1 · Evidência** | O que a medição controlada diz sobre LLM e conhecimento técnico? | TFM | nenhum | 4 |
| **P2 · Creditas** | Como isso funciona dentro de uma fintech de verdade? | trabalho | **RP** | 3 + ART‑4 |
| **P3 · Ofício** | O que quebra quando se constrói agente a sério? | segundo cérebro | nenhum | 4 |
| **P4 · Decisão** | Como se decide arquitetura em escala? | trabalho | **RP** | 2 |

Conteúdo Creditas é **P2 + P4 = 4 peças**, o mesmo peso do TFM e do ofício.

## A fila — cada peça responde uma pergunta, e só ela

**Este é o critério que separa as peças.** Se duas linhas respondem à mesma
pergunta, são a mesma peça escrita duas vezes.

| # | Data | Pilar | A pergunta que só ela responde | Título de trabalho | Artigo |
|---|---|---|---|---|---|
| 1 | 22/09 | P1 | **Como sei se o meu benchmark está me enganando?** | RAG ou grafo de conhecimento? Depende do modelo que roda por trás | **ART‑1** |
| 2 | 29/09 | P3 | **Por que o meu agente entrou em loop?** | O contrato anti-recursão que meu agente precisou ter no primeiro dia | — |
| **13** | **06/10** | P2 | **Quanto de desenvolvimento dá para entregar de forma autônoma, e o que limita esse teto?** | Limitei o que o agente autônomo pode fazer, e o gargalo não era ele | **ART‑4** |
| 3 | 13/10 | P2 | **Como medir AI em engenharia sem inventar número?** | Como a gente mede AI em engenharia (e por que medir foi a parte difícil) | — |
| 4 | 20/10 | P1 | **Qual decisão vem primeiro: modelo ou estratégia de recuperação?** | A escolha do modelo pesa mais que a estratégia de recuperação | — |
| 5 | 27/10 | P4 | **Quando a minha opinião ainda muda uma decisão de arquitetura?** | PR aberto é decisão em validação. Merge é só registro | — |
| 6 | 03/11 | P3 | **Como sei que a cópia é fiel ao original?** | Pedi ao agente que copiasse 223 documentos. Cinco saíram diferentes | **ART‑2** |
| 7 | 10/11 | P1 | **Como avalio saída de LLM sem me enganar?** | O juiz que se autoelogia, e a métrica que reprova quem acertou | — |
| 8 | **24/11** | P3 | **Como dou acesso a e-mail e Slack a um agente sem perder o sono?** | Agente que rascunha, humano que envia | — |
| 9 | 01/12 | P4 | **Por que catálogo de serviço deixou de ser documentação?** | Catálogo não é documentação. É a fonte que o agente consulta | — |
| 10 | 08/12 | P1 | **Grafo ou RAG: qual erra o quê?** | Os dois erram, e erram coisas diferentes | — |
| 11 | 15/12 | P2 | **Até onde vai um agente revisando PR de arquitetura?** | O que aprendi colocando agente para revisar PR | — |
| 12 | 22/12 | P3 | **O que sobra de um sistema pessoal depois que a novidade passa?** | Um ano de segundo cérebro | **ART‑3** |

**A #13 entrou fora da ordem, e por decisão dele (24/09).** O número diz quando a
peça nasceu; a coluna de data diz quando ela sai. Todas as peças de 06/10 em diante
deslocaram uma semana, nenhuma saiu da fila, e o trimestre passou a fechar em 22/12.

**Ela não repete duas vizinhas, e é bom saber por quê.** A #11 é sobre agente que
**confere** (revisão de PR); a #13 é sobre agente que **entrega**. A #8 é o mesmo
princípio de autonomia limitada no cérebro pessoal, sem número de organização.

### As quatro peças do TFM, e por que não se confundem

Era o maior risco da fila: quatro posts do mesmo experimento. Resolvido não por
recortar achados diferentes, mas por **cada uma responder a uma pergunta
diferente**.

| # | Responde | **Não** fala de |
|---|---|---|
| 1 | Como desenhar o benchmark — o sinal inverte conforme o gerador | qual enfoque escolher |
| 4 | Em que ordem decidir — modelo antes de enfoque | como avaliar |
| 7 | Como avaliar — autopreferência do juiz, discordância entre métricas | qual enfoque vence |
| 10 | Como cada um falha — e por que híbrido é a saída | estatística |

**#1 é método de medição. #4 é ordem de decisão. #7 é instrumento de avaliação.
#10 é modo de falha.** Nenhuma delas é "os resultados do meu TFM" — essa peça
não existe, porque ninguém lê resultado dos outros.

**O #7 nasceu de uma fusão.** A autopreferência do juiz e a discordância entre
métrica léxica e painel eram duas peças; as duas respondiam "como avaliar sem se
enganar". Viraram uma, e a vaga liberada foi para o #10, que é acionável para
quem está construindo.

## Os quatro artigos

| Id | Sai em | Ancora | O que entrega que o post não entrega |
|---|---|---|---|
| **ART‑1** | 19/09 (sex) | #1 | O experimento inteiro: tabelas, p-valores, parâmetros dos dois enfoques, as cinco limitações |
| **ART‑4** | 02/10 (sex) | #13 | O loop de 9 workflows sobre OpenHands + Bedrock, os números do primeiro mês, e por que o rework de 46% é o preço e não o defeito |
| **ART‑2** | 30/10 (sex) | #6 | A auditoria completa, por que o `sha256` responde a outra pergunta, o que "não auditável" significa |
| **ART‑3** | 18/12 (sex) | #12 | As fases que sobreviveram e as que não, com o custo de cada uma |

## As regras que evitam o desastre previsível

1. **Nada da Creditas sai sem o aval da [[deise-santos]].** Alinhado em
   princípio; **o aval é por peça**, não por programa.
2. **Número interno só publica se já foi dito publicamente**, ou com liberação
   da RP para aquele número. Em dúvida, publica-se o **método**, não a cifra.
3. **Nenhum nome de colega, cliente ou parceiro sem autorização da pessoa.** O
   aval da RP não cobre isso, e ninguém consente pelo outro. É o único
   impedimento que não é decisão dele.
4. **Nome de empresa, sistema e modelo vai escrito** — decisão dele em
   16/09/2026. O revisor **sinaliza o custo**, não mascara: reduzir o escopo do
   que se publica é escolha do autor. A consequência a saber é que nomear move o
   texto de "sobre método" para "comunicação institucional", e o aval da RP passa
   a cobrir tudo.
5. **O TFM pode ser publicado** (decisão dele, 15/09/2026). **Mas o repositório
   do dataset é privado** — não citar como fonte pública.
6. **Post com número traz a fonte.** É a única coisa que separa este conteúdo do
   resto do feed.

## Onde os textos vivem

```
memory/conteudo/
├── plano-linkedin.md              ← este arquivo
├── fonte-metricas-ai-creditas.md  ← fonte de dados do P2
├── posts/    YYYY-MM-DD_<slug>.md
└── artigos/  YYYY-MM-DD_<slug>.md
```

Data no nome é a **da publicação prevista**, nunca a da escrita.

## O calendário tem dois buracos conhecidos

- **Semana de 17/11** — [[cruzeiro-mediterraneo-2026-11]], 14 a 20/11. Vazia de
  propósito, e continua vazia depois do deslocamento: quem cairia nela foi para 24/11.
- **Defesa do TFM** — data ainda desconhecida, set/out. Quando aparecer, a
  semana dela não recebe peça de P2 nem P4, que são as que dependem de aval.

## Depois das 13 semanas

O pilar com pior engajamento perde uma vaga na rotação; o melhor ganha. **Sem
número, essa decisão vira gosto** — por isso as três métricas do board são
preenchidas toda terça seguinte.
