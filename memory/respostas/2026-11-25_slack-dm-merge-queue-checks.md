---
type: resposta
canal: slack-dm
idioma: pt-BR
contexto: explicar merge queue e evento merge_group a colega que não conseguia mergear
created: 2026-11-25
---

O workflow que roda no PR com check obrigatório precisa que tenha também o evento merge_group

Sem isso os checks obrigatórios que roda test, lint etc nunca são executados

Sim, quase todos os repos agora tem, principalmente por causa do volume de pr e do zelador

Pede pro claude habilitar o merge group nos workflow, ele sabe fazer todos os ajustes

Sim, é normal

O que não precisa mais com merge group e deixar a branch up com Master, isso é feito pelo merge group automaticamente

Então da pra varias pessoas enviar merge pra fila e ele garante o sync

Se der conflito ele remove da fila automaticamente
