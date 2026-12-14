---
name: "#2 · O contrato anti-recursão que meu agente precisou ter no primeiro dia"
tipo: post
plataforma: LinkedIn
pilar: P3 · Ofício
formato: 3 · aprendizado / erro
pergunta: Por que o meu agente entrou em loop?
fonte: segundo cérebro — hooks de ciclo de vida
data_alvo: 2026-09-29
status: revisão
aval: nenhum
gates: "1 ✓ · 2 ✓ · 3 ✓ · 4 ✓ · checar_post.py ✓"
---

# Post — LinkedIn

> **Texto puro.** Sem Markdown, sem crase, sem quebra dentro do parágrafo.

```text
Meu agente escreveu o mesmo log três vezes numa madrugada. O bug não era do modelo.

Construí um assistente pessoal que roda sozinho. Ele resume a sessão quando ela termina, faz um ciclo de hora em hora e fecha o dia de madrugada. São 5 pontos do sistema que disparam um processo novo do agente, e cada um deles é uma chance de loop.

E aí está o problema, óbvio depois e invisível antes: o processo que o agente dispara também é uma sessão do agente.

Quando a sessão de resumo termina, o gatilho de "sessão terminou" dispara. E gera outro resumo. Que termina. Que dispara.

No meu caso parou em três porque a máquina dormiu. Podia não ter parado.

A correção não é esperta, e é por isso que funciona: toda vez que o sistema inicia um agente, ele exporta CLAUDE_INVOKED_BY com o nome de quem o iniciou. E a primeira linha de qualquer hook que dispare um agente testa essa variável e sai.

A primeira linha. Não a do meio, não uma condição no fim do arquivo. A única garantia que vale é a que não depende de mais nada ter dado certo antes.

Três coisas que ficaram:

→ Todo gatilho automático precisa saber se ele mesmo é a origem. Se o seu agente pode disparar a condição que o dispara, você tem um loop.
→ Guarda de recursão é contrato, não implementação. Quem escrever o próximo gatilho precisa saber que ela existe antes de escrever, não depois de depurar.
→ Falhar aberto ou fechado é decisão, não acidente. Meus gatilhos de ciclo de vida falham abertos, porque o pior caso é perder um registro. Os de segurança falham fechados, porque ali o pior caso é o buraco que eles existem para tapar.

O que mais me chamou atenção nesse projeto é quanto do trabalho de construir agente é engenharia chata: idempotência, lock, contrato, ordem de verificação. Nada disso aparece nas demos.

Quem está colocando agente para rodar sem supervisão: qual foi o seu loop infinito?
```

---

## Notas de produção

**Série:** entra depois de [[2026-09-22_rag-vs-grafo-nao-ha-vencedor]] e antes de
[[2026-10-06_medir-ai-em-engenharia]], no ciclo de [[plano-linkedin]].

### O que mudou na reavaliação

- **A quebra de linha em 80 colunas saiu.** Era o defeito que produzia as cinco
  linhas de uma palavra só que o verificador acusou como *broetry* — não era
  escolha de estilo, era o hard wrap do arquivo virando quebra literal.
- **O bloco de código saiu, mas o nome da variável ficou.** A crase aparece
  literal no LinkedIn; `CLAUDE_INVOKED_BY` agora está na prosa, sem formatação.
- **Os três aprendizados viraram `→`**, que é o que se lê no celular.
- 2.189 → ~1.900 caracteres.

### Decisões mantidas

- **O nome da variável está no texto** (`CLAUDE_INVOKED_BY`), o que entrega que
  o harness é o Claude Code. Isso é deliberado: o argumento é arquitetural e vale
  para qualquer harness, mas esconder a ferramenta enquanto se mostra a variável
  seria meio-caminho sem ganho. **Se preferir genérico, troque por "uma variável
  de ambiente" — uma linha.**

### Antes de publicar

Rodar o verificador na versão final:

```bash
python3 .claude/skills/post-curto-linkedin/scripts/checar_post.py post.txt
```
