# Roadmap

The implementation plan for the target of [goals.md](goals.md), written on
2026-12-02. The `phase` column of the [inventory](inventory/README.md)
gives every item its phase.

## How a phase runs

1. **Start:** list the inventory rows of the phase and, for each, how it
   will be checked ([verification.md](verification.md)) and, when no
   reference defines it, its [specification](specs/README.md). Order them: what
   unblocks other work first, then what the owner asked for first, then
   what carries most risk. Set the phase to `in-progress` in
   [`dashboard/phases.tsv`](dashboard/phases.tsv).
2. **Work:** each item comes with tests, comments by the standard of
   [CONTRIBUTING.md](../CONTRIBUTING.md), and its inventory row updated.
3. **Anything left undone** gets a row in
   [`backlog/deferred.tsv`](backlog/README.md) in the same pull request,
   and the owner is told which item moved to which phase.
4. **End:** the backlog of the phase is worked, then
   `scripts/check-backlog.py --phase NAME` and `scripts/check-all.sh` pass.
   A row that still cannot be done moves to a named later phase, with the
   owner told. The phase is set to `done`, and its estimate is corrected
   here and in [`dashboard/forecast.tsv`](dashboard/forecast.tsv).

## Phases

The dashboard reads this table: keep its form, one row per phase, the id in
bold at the start of the first cell, the number of inventory rows (or `-`)
and the estimate in days (or text, such as "In progress").

| Phase | What it delivers | Inventory rows | Estimate (days) |
| --- | --- | --- | --- |
| **S0** Fundação | Papéis em team.md, ruleset de time, CODEOWNERS gerado, gate de revisão no CI, .gitattributes, skills sem symlink, convenções | 8 | 4 |
| **S1** Registros sem conflito | ADRs, ids checados contra a main, fragmentos de HISTORY e log, merge=union, dashboard gerado pós-merge, sessões fora do repositório | 7 | 5 |
| **S2** Coordenação | claim-work, sync-with-main, overlap.py, handoff-work, estado do time no status.py, acordos do time | 6 | 4 |
| **S3** Decisões e contratos | Matriz de decisão, propose-decision, contratos versionados, padrões de paralelismo, revisão de PR alheio, relatórios por pessoa | 7 | 5 |
| **S4** Agentes e máquinas | install.sh join, versões fixadas, arquivos pessoais, atualização do kit por mantenedor, paridade testada, custo da revisão | 7 | 4 |
| **S5** Piloto | Duas semanas com 2 ou 3 pessoas e agentes diferentes num projeto real, e release | 2 | 10 |

**Estimate: about 32 working days**, between 25 and 45. It is an
estimate, not a commitment, and each phase corrects it when it ends.

A phase whose name begins with `Security audit` is a milestone that the
plan judged critical for security; it runs the standard audit of
[security](security/README.md) and closes only with it recorded.

## Out of scope, kept on record

Rows of the inventory that are out of the phases keep their row and their
reason. Taking one back in is a new decision in [decisions.md](decisions.md).
