# Project log

The history of project-kit-for-squads from its first day, written to be read on
its own: what was done, each decision with its reason, and what each
decision led to. It is the source for posts about the project and for the
project page, and the long form of [decisions.md](decisions.md), which
keeps one row per decision.

**This is a living document.** Whoever closes a set of tasks adds an entry
to [the timeline](#timeline) and, when a decision was taken or replaced, to
[the decisions](#decisions-with-their-reasons-and-consequences). See
[Keeping this log](#keeping-this-log).

Dates are the owner's local dates (America/Sao_Paulo).

## project-kit-for-squads in one paragraph

O modo time do Project Kit, para squads que trabalham no mesmo
repositório com pessoas, máquinas e agentes de código diferentes. Feito
por Brahm, que decide e aprova, com agentes de código que escrevem o
código, os testes e a documentação. Em 2026-12-02 está no planejamento.

## Why the project exists

Nas palavras do Brahm: evoluir o project kit que hoje foi feito para ser
usado por uma única pessoa, em um único agente de código, em um único
repositório, para passar a ser usado por várias pessoas diferentes, em
máquinas diferentes, com agentes de código diferentes, todos usando o
mesmo project kit no mesmo repositório.

## Timeline

### 2026-12-02: planejamento

- O kit 1.17.0 foi instalado e analisado peça por peça; o inventário do
  que muda está em [squad-kit.md](squad-kit.md) e em
  [inventory/squad.tsv](inventory/squad.tsv), com seis fases no roadmap.
- Decidido o alvo (D-001) e assumidas, à espera de confirmação, as
  decisões D-004 a D-012.
- Nada ficou para trás.

## Decisions, with their reasons and consequences

### D-001: o alvo (2026-12-02)

**Decision.** O modo time do Project Kit, pronto quando o inventário de
squad-kit.md estiver feito e validado num piloto.

**Why.** Pedido do Brahm: o kit de hoje assume uma pessoa, um agente e
um repositório.

**What followed.** O inventário S-001 a S-039 e as fases S0 a S5.

### D-004 a D-012: as escolhas assumidas (2026-12-02)

**Decision.** Modo time no mesmo kit (D-004), squads de 2 a 8 (D-005),
um decisor e donos de área (D-006), GitHub com rulesets (D-007),
métricas de sessão opt-in (D-008), revisão paga pela organização
(D-009), repositório em pt-BR (D-010), estado vivo no GitHub (D-011), CI
como autoridade (D-012).

**Why.** Cada uma tem o motivo na seção correspondente de
[squad-kit.md](squad-kit.md). Em resumo: um segundo kit divergiria do
primeiro; um arquivo commitado por claim exigiria escrever na main a
cada hora; um hook local não protege quem não o tem.

**What followed.** Todas esperam a confirmação do Brahm.

## What changed direction, and what it cost

Decisions that replaced earlier ones, and the rework each caused.

## Where the project stands, and what comes next

Dated.

## Keeping this log

This log is one of the documents updated throughout the project, with the
inventory, the backlog register, the dashboard and HISTORY.md.

1. At the end of each set of tasks, add an entry to the timeline: the
   date, what was delivered with its pull requests, and what was left
   undone and where it went. Add the same changes, one short line each, to
   [HISTORY.md](../HISTORY.md).
2. When the owner takes a decision, or one is replaced, add it to
   [decisions.md](decisions.md) first, then here with its reason, in the
   owner's words where they exist, and its consequences. Never rewrite an
   old entry to fit a new decision: add the new one and say what it
   replaced.
3. When a consequence only shows later (an estimate missed, a decision
   that cost rework), add it to the decision it belongs to and to "What
   changed direction".
4. Keep the numbers dated.
