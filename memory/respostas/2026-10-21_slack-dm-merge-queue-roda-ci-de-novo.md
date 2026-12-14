---
type: resposta
canal: slack-dm
idioma: pt-BR
contexto: explicacao-tecnica
created: 2026-10-21
---

é o processo do merge queue do github, ele vai empilhando merge, e a cada merge ele faz update com master/main novamente. Por conta disso precisa rodar test/lint novamente. Tanto que diferente do processo anterior de merge, não precisa de esta com branch atualizada para enviar para fila

Agora sobre o por que foi adicionado é por conta de agentes autonomos vamos cada vez mais fazer tarefas.

O auto-merge só funciona bem de forma autonoma com merge queue

>  E seria possível reaproveitar os resultados da pipe do pr ?
Não pelo ponto que comentei, se ele faz update branch no processo de queue, e por conta disso precisa rodar test/lint novamente
