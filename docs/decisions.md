# Decision log

One row per decision, newest first. A decision is never erased: when
another replaces it, its status becomes "Replaced by D-nnn" and it moves to
the second table. The owner of the project takes the decisions; the date is
the day they were taken. The reason and the consequences of each one are
in the [project log](project-log.md#decisions-with-their-reasons-and-consequences).

Agents and contributors do not take the owner's decisions: the goal, the
scope, and anything that conflicts with a row of this page. When a task
conflicts with a current decision, they stop and ask the owner. What the
owner left unspecified and the work needs, an agent settles so that the
work keeps moving, and records here with its reason and the status
"Current (assumed, not contested)" until the owner confirms it or replaces
it. Rule 3 of [AGENTS.md](../AGENTS.md) draws the line.

## Current

| Id | Date | Decision | Status |
| --- | --- | --- | --- |
| D-012 | 2026-12-02 | A garantia do modo time fica no CI e nas regras do GitHub; hooks locais só avisam | Current (assumed, not contested) |
| D-011 | 2026-12-02 | O estado vivo (quem está fazendo o quê) fica em issues e PRs do GitHub, não em arquivos do repositório | Current (assumed, not contested) |
| D-010 | 2026-12-02 | O repositório deste projeto é em pt-BR; o que for levado ao brahm/project-kit será traduzido para inglês | Current (assumed, not contested) |
| D-009 | 2026-12-02 | A revisão automática do modo time é paga por uma chave de API da organização, não pelo plano pessoal de um membro | Current (assumed, not contested) |
| D-008 | 2026-12-02 | Métricas de sessão ficam fora do repositório; publicação agregada por pessoa é opt-in | Current (assumed, not contested) |
| D-007 | 2026-12-02 | O modo time exige organização com GitHub Team ou repositório público, porque precisa de rulesets | Current (assumed, not contested) |
| D-006 | 2026-12-02 | Um decisor de produto e donos por área técnica, registrados em docs/team.md | Current (assumed, not contested) |
| D-005 | 2026-12-02 | O modo time é desenhado para squads de 2 a 8 pessoas | Current (assumed, not contested) |
| D-004 | 2026-12-02 | A versão squad é um modo time do mesmo Project Kit, não um kit separado; o modo solo é um time de uma pessoa | Current (assumed, not contested) |
| D-003 | 2026-12-02 | O que não tem sentido para um time de uma pessoa é marcado N/A no modo solo, e o inverso | Current |
| D-002 | 2026-12-02 | Itens fora de escopo mantêm sua linha e seu motivo no inventário | Current |
| D-001 | 2026-12-02 | O alvo é o modo time do Project Kit: várias pessoas, máquinas e agentes de código no mesmo repositório, com o inventário de docs/squad-kit.md feito e validado num piloto | Current |

## Replaced

| Id | Date | Decision | Status |
| --- | --- | --- | --- |
