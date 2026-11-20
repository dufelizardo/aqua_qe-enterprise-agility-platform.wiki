# Como trabalhamos

O projeto é controlado por Issues do GitHub, no mesmo modelo de um projeto Jira.

## Tipos de item

Cada issue nasce de um formulário e recebe a label do tipo:

| Tipo | Label | Quando usar |
|---|---|---|
| Épico | `tipo: épico` | Agrupa histórias e tarefas de um objetivo (épicos EP01 a EP10 do PRD). |
| História | `tipo: história` | Funcionalidade com critérios de aceite. Cada critério vira ao menos um caso de teste. |
| Bug | `tipo: bug` | Comportamento diferente do especificado. |
| Tarefa | `tipo: tarefa` | Trabalho técnico ou operacional. |
| Spike | `tipo: spike` | Investigação com prazo, antes de implementar. |
| Débito técnico | `tipo: débito técnico` | Algo que funciona, mas precisa melhorar. |

Outras labels: `prioridade: alta | média | baixa`, `área: backend | frontend | infra | testes | documentação`, `origem: revisão` (achados REV-xx) e `origem: decisão` (decisões Dxx pendentes). Para fechar sem fazer: `resolução: duplicada | inválida | não será feita`.

A label `teste instável` é aplicada pelo próprio pipeline quando um teste de aceitação falha e passa na reexecução. Essas issues entram no backlog para correção: teste instável esconde defeito.

## Fases

Os marcos (milestones) são as fases do PRD, seção 13: **MVP**, **Fase 2** e **Fase 3**.

## Quadro

[Quadro do projeto](https://github.com/users/dufelizardo/projects/11), com o fluxo:

**Backlog → Refinamento → Pronto → Em andamento → Em revisão → Concluído**

- **Refinamento:** critérios de aceite, requisitos relacionados (PRD-RF, SSD, ADR) e dependências definidos.
- **Em revisão:** PR aberto, com `Fecha #<issue>` na descrição.
- **Concluído:** mergeado na `developer` e com os testes verdes.

## Código e promoção

```text
feature/<issue>-<nome> ──PR──▶ developer ──(testes verdes)──▶ PR automático ──(aceitação verde)──▶ main
```

- Toda mudança entra por PR na `developer`, usando o [template de PR](https://github.com/dufelizardo/aqua_qe-enterprise-agility-platform/blob/main/.github/pull_request_template.md).
- Endpoint novo exige caso Robot (sucesso, 400, 403 e 404), como manda o [plano de QA](https://github.com/dufelizardo/aqua_qe-enterprise-agility-platform/blob/main/doc/QA.md).
- A promoção para a `main` (prod) é automática quando todos os testes passam: um push verde na `developer` abre o PR de promoção, e ele é mergeado sozinho com a aceitação verde.
- Falhas de rede são retentadas até 3 vezes; testes que falham rodam mais uma vez; o job de aceitação é retentado até 2 vezes, com comentário no PR. Falhas de código (backend, frontend) não são retentadas. Detalhes no [plano de QA, seção 9](https://github.com/dufelizardo/aqua_qe-enterprise-agility-platform/blob/main/doc/QA.md#9-ambiente-e-execução). Detalhes em [Operação, seção 3](https://github.com/dufelizardo/aqua_qe-enterprise-agility-platform/blob/main/doc/OPERACAO.md#3-fluxo-de-promoção).
- Decisões de arquitetura viram ADR no [SAD, seção 10](https://github.com/dufelizardo/aqua_qe-enterprise-agility-platform/blob/main/doc/SAD.md#10-decisões-de-arquitetura).
