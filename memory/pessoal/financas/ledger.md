---
name: Ledger financeiro
tipo: planilha de finanças
conta: pessoal
fonte: google-sheets
acesso: .claude/scripts/ledger.py
gerenciada_por: agente
---

# Ledger — a fonte estruturada das finanças

Planilha da conta `aureliosaraiva@gmail.com`, **escrita só pelo agente**. Criada em
2026-09-14 (Fase 10).

- **ID:** `1d7mYLIGlS96ufbN3ADCDanI2IomrhRf7BEh8M_ltNoE`
- **Override:** variável `SECOND_BRAIN_LEDGER_ID`

Não confundir com [[planilha-cuentas]], que é dele e ele edita à mão. Misturar as
duas criaria conflito de edição e destruiria a garantia de append-only desta.

## Por que uma planilha, e não markdown

Dado transacional em markdown não soma, não filtra e não pivota. Relatório
financeiro gerado relendo prosa erra sem avisar — e erro de dinheiro que não avisa
é o pior tipo. A planilha é a camada consultável; o markdown é o relatório.

## As três camadas

| Camada | Onde | O quê |
|---|---|---|
| Prova | `_raw/financas/<conta>/YYYY-MM.*` | O PDF/CSV como o banco mandou |
| Dado | esta planilha | Uma linha por lançamento |
| Memória | `memory/pessoal/financas/YYYY-MM.md` | Só agregado por categoria |

**Nenhuma transação individual chega em `memory/`.** A regra "nenhum segredo dentro
de `memory/`" continua valendo palavra por palavra.

## Abas

| Aba | Quem escreve | Papel |
|---|---|---|
| `transacoes` | agente | O ledger. `hash` na coluna A é a chave de dedup |
| `contas` | **ele** | Catálogo: slug, tipo, banco, moeda, últimos 4 |
| `categorias` | **ele** | `padrao_regex` → categoria. Editar aqui recategoriza tudo |
| `saldos` | agente | Saldo declarado × calculado. `delta ≠ 0` trava o relatório |
| `recorrentes` | agente | Assinaturas com data de renovação |
| `_meta` | agente | Schema, convenções, versão |

As duas que ele edita são de propósito: regra de categorização muda toda semana no
começo, e exigir código para isso mataria o hábito.

## Convenções que não dá para adivinhar

- **`--declarado` sem `--acumulado` é o MOVIMENTO do mês, não o saldo.** A fórmula
  da aba `saldos` filtra por período (`SUMIFS` com conta **e** período), então
  declarar ali o saldo final do extrato produz um delta enorme que parece erro de
  parse e não é. Quando o export cobre desde a abertura da conta — o caso da N26 —
  o que vale é `ledger.py saldo --conta <slug> --acumulado --declarado <saldo>`:
  confere o saldo final contra **todo** o ledger daquela conta, e um lançamento
  perdido em qualquer mês aparece. O período fica gravado como `ACUM`, que é
  rótulo, não filtro, e o `report` o aceita como cobertura de qualquer mês.
- **Sem saldo declarado, `report` não roda.** Corrigido em 2026-09-14: antes ele
  só travava com `delta ≠ 0`, então um período **sem nenhuma linha de conferência**
  passava direto — ausência de conferência com cara de conferência OK. Agora toda
  conta com lançamento no período precisa de linha em `saldos`.
- **Despesa é negativa, receita é positiva.** Somar sem isso dá número sem sentido.
- **Sem conversão de moeda.** `EUR` e `BRL` convivem e são agregados separadamente.
  Taxa histórica inventada é pior que nenhuma conversão.
- **`descricao_norm` tem todo bloco de 4+ dígitos trocado por `#`.** Isso é o que
  faz dois exports do mesmo mês deduplicarem — e, de quebra, mantém PAN parcial
  fora da coluna.

## Duas flags que o extrato da N26 obrigou a criar

- **`--filtro COLUNA=VALOR`** (repetível, AND). O export da conta principal traz
  os Spaces dentro dele. Sem corte por coluna, ou se perde o Space ou se conta o
  mesmo euro duas vezes — e **o dedup por hash não protege**, porque o slug da
  conta entra na chave. Ver [[contas]].
- **`--mapa 'descricao=A|B'`** — primeira coluna não-vazia. A N26 deixa
  `Partner Name` em branco em 51 transferências e põe o conteúdo em
  `Payment Reference`. Sem fallback, essas linhas entram sem descrição, e
  descrição vazia normaliza para vazio: **colidem entre si no hash** e somem.

## Fluxo de um extrato novo

```bash
# 1. o original entra na camada de prova
uv run --project .claude/scripts python .claude/scripts/ingest.py add \
    _raw/_inbox/extrato.csv --tipo extrato-conta --fonte <conta-slug> --periodo 2026-08

# 2. simule antes de escrever
uv run --project .claude/scripts python .claude/scripts/ledger.py import \
    _raw/financas/<conta-slug>/2026-08.csv --conta <conta-slug> --moeda EUR \
    --mapa 'data=Fecha,descricao=Concepto,valor=Importe' \
    --formato-data '%d/%m/%Y' --decimal , --delimitador ';' \
    --fonte-id fin-2026-08-<conta-slug> --simular

# 3. importe, depois feche o mês contra o saldo do extrato
uv run --project .claude/scripts python .claude/scripts/ledger.py saldo \
    --conta <conta-slug> --periodo 2026-08 --declarado <saldo-do-extrato>

# 4. relatório — recusa sair se o delta não fechar
uv run --project .claude/scripts python .claude/scripts/ledger.py report \
    --periodo 2026-08 --saida memory/pessoal/financas/2026-08.md
```

## Pendências

- [x] Popular `contas` com as contas reais dele — **quatro** da N26, ver [[contas]]
- [x] Popular `categorias` — 32 regras derivadas do extrato real. **A aba é dele**;
      1.086 dos 3.380 lançamentos ainda estão sem categoria
- [x] Primeiro extrato real — N26, 3.380 lançamentos de 2023-06 a 2026-09
- [x] **Saldo conferido** — as quatro contas N26 fecham com delta 0,00 em `ACUM`,
      conferidas contra o app por ele em 2026-09-14. Vale até a data final de cada
      export, não até hoje
- [ ] **Extrato de `wise`, `nubank` e `ailos-unilos`** — slugs criados, zero
      lançamento. O Nubank é o que mais falta: sem ele, todo mês de viagem ao
      Brasil aparece como mês barato
- [ ] **4 lançamentos do MyInvestor com `periodo` gravado como serial do Sheets**
      (`46113`, `46143`, `46266`) — anteriores a esta sessão. Ficam fora de
      qualquer `report` por período, em silêncio
- [ ] `recorrentes` resolve o check de renovação de assinatura que está riscado no
      [[HEARTBEAT]]
