# A caixa do Cowork

O que o Cowork (e qualquer cliente ligado ao MCP `second-brain`) aprende numa
sessão cai aqui, um arquivo por anotação, criado por `cofre_anotar`.

**Isto não é memória.** É fila. Quem promove daqui para `memory/` é a triagem
da reflexão diária, que roda com os hooks de segurança e com o `sync.sh` — os
mesmos guards que um cliente MCP não tem. Nada aqui é verdade do cofre até
passar por lá.

É o mesmo contrato que a conta P já cumpre: escreve na própria caixa, e a
reflexão da conta T promove. O número de escritores de memória curada continua
sendo dois, que é o que o D4 decidiu em 2026-11-22.

## Duas entradas, um formato

- **Pelo MCP** (`cofre_anotar`): o servidor grava e commita.
- **Pela pasta vinculada** (Cowork com o repositório montado): o Cowork escreve o arquivo
  direto, seguindo `COWORK.md`, e **não commita** — o commit sai na consolidação.

## Formato

Frontmatter com `titulo`, `origem`, `capturado_em` e `triado: false`; a entrada pela
pasta acrescenta `tipo`, `perfil`, `confianca` e `fontes` (modelo em `COWORK.md`).
Append-only enquanto não for triado.

## Consolidação

À parte da reflexão diária: `.claude/prompts/consolidar-cowork.md`, rodado no Claude
Code. Marca `triado: true` com o `destino`, em vez de apagar.

## Por que um arquivo por anotação

Duas sessões podem anotar no mesmo minuto. Arquivo único por dia, em append,
perderia uma das duas se as escritas se cruzassem — é o mesmo motivo pelo qual
o daily log e o Obsidian não convivem no arquivo do dia corrente.
