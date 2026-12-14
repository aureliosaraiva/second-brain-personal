# second-brain-personal

Workspace **pessoal** do Personal OS. Este repositório contém **só dados**: conhecimento e memória em Markdown (`memory/`), originais (`_raw/`), dados normalizados (`_normalized/`), relatórios, estado dos ciclos (`state/`) e a configuração do workspace (`workspace/config.env`, identificadores sem segredos).

Não há código, hooks nem configuração de assistente aqui. Os agentes não operam dentro deste repositório: eles falam com o `second-brain-engine`, que expõe as operações por MCP e recebe este vault como volume.

`.gitattributes` impede conversão de quebra de linha em `_raw/`, `_normalized/` e `_reports/`: o conteúdo no Git é byte a byte o original.

Origem: copiado sem alteração de conteúdo do repositório legado `second-brain` no commit `02b3b07` (2026-12-14), preservando os caminhos relativos.
