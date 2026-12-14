---
name: "#3 · Como a gente mede AI em engenharia (e por que medir foi a parte difícil)"
tipo: post
plataforma: LinkedIn
pilar: P2 · Creditas
formato: 3 · aprendizado / erro
pergunta: Como medir AI em engenharia sem inventar número?
fonte: "[[fonte-metricas-ai-creditas]]"
data_alvo: 2026-10-06
status: rascunho
aval: RP Creditas — obrigatório antes de publicar
gates: "1 pendente (RP) · 2 pendente (números) · 3 ✓ · 4 ✓ · checar_post.py ✓"
---

> **Duas pendências antes de sair.** As lacunas `‹ ›` só se preenchem rodando a
> query de [[fonte-metricas-ai-creditas]], e o texto inteiro precisa do aval da
> [[deise-santos]] — o alinhamento cobre a série, não esta peça.
>
> **E um bloqueio específico:** enquanto o harness estiver aplicando label de AI
> por conta própria, o percentual de adoção sai inflado. Sem essa confirmação, o
> post sai sem o primeiro número e continua de pé.

# Post — LinkedIn

> **Texto puro.** Sem Markdown, sem quebra dentro do parágrafo.

```text
Todo mundo tem número de AI para mostrar. Quase ninguém tem número que sobrevive a uma pergunta.

A pergunta é sempre a mesma: comparado com o quê?

Na Creditas, os agentes já estão dentro do fluxo de engenharia, do ticket ao pull request. A parte difícil não foi fazer os agentes funcionarem. Foi construir uma medição em que eu mesmo acreditasse.

Três coisas que aprendi tentando:

→ Se você não instrumentou o pull request antes, não tem linha de base. A gente tem um serviço, o pull-request-analyzer, que valida todo PR da organização e emite um evento no merge: quem abriu, quando foi o primeiro commit, quando teve review, quantas linhas, qual time.

Isso existia muito antes dos agentes, e é só por isso que hoje dá para comparar. Instrumente o fluxo primeiro, ligue o agente depois.

→ A classificação precisa ser determinística, e tem que haver uma só. Os PRs recebem creditas:ai:assisted ou creditas:ai:generated conforme a proporção entre commits feitos com AI e commits humanos. Por um tempo, duas ferramentas diferentes aplicavam o mesmo rótulo, e uma delas errava em quase todo PR.

O percentual de adoção ficou inflado, e nada acusava. Não dá erro. Dá um número maior.

→ Velocidade sozinha não é resultado. O par dela é retrabalho. Lead time caindo é fácil de conseguir e fácil de vender, e pode ser código entrando mais rápido e voltando mais rápido também.

E a parte que quase ninguém conta: a nossa primeira versão da métrica de retrabalho estava errada.

Ela comparava as linhas do PR contra os commits recentes da branch principal, excluindo os commits do próprio PR.

Só que em squash e em rebase o commit que entra na main recebe um identificador novo, que não estava na lista de exclusão. O PR era comparado consigo mesmo, e o que ele acabara de escrever aparecia como retrabalho.

O número dizia mais sobre a estratégia de merge do repositório do que sobre o código.

Corrigimos a âncora: a idade da linha passou a vir de blame contra o merge base real do PR, ancorada na data de merge. E o denominador virou o total de linhas tocadas. Os valores de antes e de depois não são comparáveis, e a gente não plota os dois na mesma série.

De quebra, mudamos o nome: era rework rate, virou code churn. O cálculo sempre foi o de churn da GitClear, no nível da linha. O rework rate do DORA é outra conta.

‹número 1›
‹número 2›
‹número 3›

Meça o fluxo antes de automatizá-lo. Tenha uma fonte só para cada rótulo. E para toda métrica de velocidade, escolha a de qualidade que anda ao lado dela.

Quando o número estiver errado, conserte o número. Não preserve a série ruim por apego ao histórico.

Quem está medindo AI em engenharia: qual métrica sobreviveu ao primeiro trimestre?
```

---

## Notas de produção

### O que a reavaliação corrigiu

| Antes | Agora |
|---|---|
| **3.944 caracteres** — estourava o limite de 3.000 da plataforma | ~2.500 |
| `**negrito**` em Markdown | texto puro |
| Quebra em 80 colunas | parágrafo em linha única |
| Três parágrafos acima de 280 caracteres | quebrados |
| Sistemas descritos genericamente | **nomeados**: `pull-request-analyzer`, `creditas:ai:*`, code churn |

**Nada está mascarado — decisão dele em 16/09.** Uma versão anterior trocava
"Creditas" por "numa fintech" e descrevia o `pull-request-analyzer` como "um
serviço que valida todo PR". Isso reduzia a superfície de aval, mas era decisão
que não é minha de tomar.

**O que isso muda para a RP:** com nome de empresa e de sistema no corpo, o post
deixa de ser sobre método e passa a ser comunicação institucional. O aval dela
agora é sobre tudo, não só sobre os números. Vale mandar assim e deixar que ela
corte o que achar necessário — é mais rápido que negociar em abstrato.

### As lacunas

Rodar a query de [[fonte-metricas-ai-creditas]] e escolher **três** números —
não mais. A ordem de preferência:

1. % de PRs merged com envolvimento de AI, e a curva do ano
2. lead time mediano do PR, com e sem AI
3. code churn médio, com e sem AI — **pós-correção, só a série nova**

**Se o primeiro não puder sair** (label ainda contaminada), o post funciona com
os outros dois. Se nenhum puder sair, ele funciona só com o método — fica menos
forte e continua verdadeiro.

### O vocabulário

**Code churn, não rework rate.** O cálculo é o de churn da GitClear, no nível da
linha. O rework rate do DORA é outra conta, sobre falha de entrega. No post o
termo aparece só como "retrabalho", em português, o que evita a armadilha — mas
se alguém perguntar nos comentários, a distinção importa.

### Antes de publicar

1. **Aval da RP nesta peça.**
2. **Confirmar se o harness parou de aplicar a label própria.**
3. **O texto nomeia empresa, serviço e labels.** Nenhum nome de pessoa — e isso
   continua exigindo autorização individual, que é coisa diferente do aval da RP.
4. Rodar o verificador depois de preencher as lacunas — os números mudam a
   contagem.
5. **Carrossel:** as três lições, um slide cada, mais um de fechamento.
