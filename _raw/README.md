# `_raw/` — a camada de origem

Aqui vive o **arquivo original, byte a byte**. É a fonte oficial de dados do
segundo cérebro: tudo o que `memory/` afirma tem de ser rastreável até um
arquivo desta pasta.

## Três regras

1. **Nada aqui é editado depois de entrar.** Corrigiu? Ingere de novo, com um
   `id` novo. O original errado continua sendo o que o banco mandou naquele dia.
2. **Nada entra sem passar pelo `ingest.py`.** Copiar à mão funciona no dia e
   quebra o `verify` na semana seguinte — o `manifest.ndjson` é que dá existência
   ao arquivo.
3. **Isto é versionado.** Decisão explícita do Aurelio em 2026-09-14: extrato,
   fatura e transcrição da Creditas entram no git. Git é append-only de fato —
   o que for commitado aqui fica no histórico para sempre.

## Como entra

```bash
# 1. jogue o arquivo em _raw/_inbox/ (ou aponte direto para ele)
uv run --project .claude/scripts python .claude/scripts/ingest.py inbox

# 2. registre
uv run --project .claude/scripts python .claude/scripts/ingest.py add \
    _raw/_inbox/fatura.pdf --tipo fatura-cartao --fonte cartao-xyz --periodo 2026-08

# 3. confira
uv run --project .claude/scripts python .claude/scripts/ingest.py verify
```

## O manifest

`manifest.ndjson` é append-only, uma linha por documento, **só metadado** — nome,
hash, período, para onde foi destilado. É ele que dá:

- **proveniência** — a nota em `memory/` cita o `id`, o `id` acha o arquivo;
- **idempotência** — o `sha256` recusa o mesmo extrato reenviado pelo banco;
- **inventário verificável** — `verify` compara manifest × disco;
- **fila de destilação** — `destilado: false` é o que o heartbeat consome.

## Onde mora o quê

| Caminho | Conteúdo |
|---|---|
| `_inbox/` | Zona de pouso. Esvaziar é o objetivo |
| `financas/<conta-slug>/YYYY-MM.<ext>` | Extrato e fatura |
| `reunioes/YYYY-MM-DD_<slug>/` | Ata do Gemini, página do Notion, transcrição |
| `documentos/<slug>/` | O resto |

## A camada financeira não para aqui

O PDF do extrato é a **prova**; o dado consultável vive na planilha-ledger da
conta Google pessoal (`_meta` dela descreve o schema). Markdown não soma, não
filtra e não pivota — e relatório financeiro gerado relendo prosa é relatório
que erra sem avisar.

`memory/` recebe só o agregado e o ponteiro. A regra "nenhum segredo dentro de
`memory/`" continua valendo palavra por palavra.
