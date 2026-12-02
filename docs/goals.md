# Goals of project-kit-for-squads

*Set on 2026-12-02. Each rule points to its entry in
[decisions.md](decisions.md).*

project-kit-for-squads é a versão do Project Kit para squads: várias pessoas, máquinas e agentes de código no mesmo repositório.

## The target

O modo time do Project Kit: o mesmo kit, instalado uma vez num
repositório, usado por 2 a 8 pessoas (D-005), em máquinas diferentes,
cada uma com o agente de código que preferir, sem conflito de merge nos
registros, com a garantia no CI (D-012) e com quem decide o quê escrito
(D-006). Pronto quer dizer: todas as linhas `In` de
[inventory/squad.tsv](inventory/squad.tsv) feitas, e o piloto da fase S5
concluído sem atrito que não tenha virado lição. A análise que deu
origem ao inventário está em [squad-kit.md](squad-kit.md) (D-001).

## The rules of the target

1. **In scope:** what counts, and which reference sets the behaviour (D-001).
2. **Out of scope but kept on record:** what is not built, with the reason.
   Such rows stay in the inventory with their mark and reason, and the
   architecture must not rule them out (D-002).
3. **Not applicable:** what has no meaning on this platform, unless the
   platform has an equivalent (D-003).
4. **A new version of the reference** is a review of the inventory, not a
   change of target in the middle of a phase.

## Verification

What the work is checked against, and where: see
[verification.md](verification.md).

## Technology and distribution

A mesma do Project Kit: bash, Python 3.11 ou mais novo, `gh`, GitHub
Actions e os arquivos de configuração de cada agente. O modo time é
distribuído pelo mesmo `install.sh` (D-004).

## Documentation and code

The project is documented for outside contributors, human or agent:
architecture, decisions, roadmap and diagrams. Every source file is
commented so that a person or an agent understands how it works by
reading it alone ([CONTRIBUTING.md](../CONTRIBUTING.md#comments)).

## What is not done

Whatever a set of tasks leaves undone is recorded with its reason in
[backlog](backlog/README.md), and the backlog of a phase is worked at the
end of that phase.
