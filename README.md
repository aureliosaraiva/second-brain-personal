# second-brain-personal

Workspace **pessoal** do Personal OS: conhecimento curado e memória em Markdown.

- Código: repositório `second-brain-engine`. Este repositório não contém código.
- Dados brutos (`_raw/`), normalizados (`_normalized/`) e relatórios (`_reports/`) ficam fora do Git, no volume privado `../volumes/personal`, e aparecem aqui como links simbólicos locais. Para recriá-los: `ln -s ../volumes/personal/_raw _raw` (idem para os demais).
- Configuração do workspace (identificadores, sem segredos): `workspace/config.env`.
- Para operar o engine sobre este vault: `SECOND_BRAIN_ROOT=<caminho deste repositório>`.

Origem: copiado sem alteração de conteúdo do repositório legado `second-brain` no commit `02b3b07` (2026-12-14), preservando os caminhos relativos para manter links e referências.

Contém `memory/pessoal`, `memory/conteudo`, `memory/respostas`, os arquivos de identidade e memória comum da raiz de `memory/`, modelos, inbox e as skills de escrita.
