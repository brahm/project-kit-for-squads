# Project Kit para squads: inventário, padrões e recomendações

*Escrito em 2026-12-02, a partir do Project Kit 1.17.0
(<https://github.com/brahm/project-kit>). As decisões citadas (D-nnn)
estão em [decisions.md](decisions.md) e os itens (S-nnn) no
[inventário](inventory/squad.tsv).*

## Resumo

O kit de hoje já resolve metade do problema: o `AGENTS.md` é a fonte
única das regras e os hooks existem para Claude Code, Codex, Gemini CLI,
Cursor e Copilot. O que quebra num time não é a troca de agente. Quebra
em três lugares:

1. **Há um único "owner"** que decide, aprova e recebe todos os
   relatórios. Num squad há várias pessoas com direitos diferentes, e o
   kit não tem onde dizer quem decide o quê.
2. **Os registros são arquivos únicos com ids sequenciais**
   (`decisions.md`, `project-log.md`, `HISTORY.md`, os TSV do inventário,
   do backlog e do dashboard, `D-nnn`, `B-nnn`, `F-nnn`). Com duas
   branches abertas ao mesmo tempo, todas mexem nas mesmas linhas e
   pegam o mesmo próximo número. Isso vira conflito de merge em todo PR.
3. **A garantia está na máquina de quem trabalha** (hooks locais,
   `pre-push` escrito só na máquina que criou o projeto, `.codex` que
   precisa de confiança por máquina, symlinks que não sobrevivem ao
   Windows). Numa pessoa só isso basta. Num time, quem não tem o hook
   passa sem ninguém notar.

O trabalho, então, é: dar ao kit um **modelo de papéis**, trocar os
**registros compartilhados por registros que não conflitam**, e mover a
**garantia para o CI e para as regras do GitHub**. Quase todo o resto
(skills, ponytail, Second Brain, revisão de segurança) serve como está,
com ajustes de vocabulário.

## Você está certo, em parte

Você imagina que a versão squad precisa ser mais rígida e formal. Ela
precisa, **nos pontos de coordenação**, e não no trabalho de cada um.

**Onde a rigidez paga:**

- Contratos entre partes do sistema (APIs, esquemas, fronteiras de
  módulo). São o que deixa duas pessoas trabalharem em paralelo sem se
  falar.
- Quem decide o quê. Hoje a regra 3 diz "o owner decide". No squad isso
  precisa de uma matriz por área, ou todo agente vai parar e perguntar a
  todo mundo.
- O que entra na `main`: checagens obrigatórias no CI, aprovação de outra
  pessoa, CODEOWNERS, fila de merge. Isso é barato porque é automático.
- O formato dos registros e dos ids, porque é isso que evita o conflito.

**Onde a rigidez atrapalha, e eu manteria leve:**

- O fluxo individual dentro de uma branch: como a pessoa planeja, que
  agente usa, quantos commits faz, se escreve spec antes. O kit já diz
  "como chegar lá é com você" e isso deve continuar.
- O tamanho do `AGENTS.md`. Toda regra nova é lida por todo agente de
  todo membro em toda sessão. Cada pessoa paga em tokens e em atenção do
  agente. A própria filosofia do kit ([lessons.md](lessons.md)) diz:
  uma checagem antes de uma regra. No squad isso vale em dobro.
- Cerimônias. Um squad pequeno não precisa de comitê de arquitetura nem
  de aprovação de ADR por votação. Precisa saber quem é o dono de cada
  área e que a decisão fica escrita.

Resumindo minha opinião: **formalize os contratos e a coordenação, e
automatize a formalidade.** Uma regra que só existe em texto vai ser
seguida por alguns agentes e ignorada por outros. Uma regra que existe
como check no CI é seguida por todos, inclusive pelas pessoas.

Há mais um ponto em que eu discordaria de um caminho natural:
**não faça um segundo kit.** Uns 80% do que existe serve aos dois casos.
Dois templates vão divergir em meses. Proponho um **modo time** no mesmo
kit (`install.sh new --team`, `init-project.sh --team`), em que o modo
solo é o caso de um time de uma pessoa (D-004).

## Princípios da versão squad

Estes princípios guiam cada linha do inventário abaixo.

1. **O CI é a autoridade, os hooks são conveniência.** Tudo que é
   obrigatório roda no CI e é exigido pelo ruleset da `main`. O hook
   local só avisa mais cedo. Assim, um membro com Pi, com um agente novo
   ou sem agente nenhum segue as mesmas regras.
2. **Um arquivo por registro, nada gerado no commit.** O que várias
   branches escrevem ao mesmo tempo vira um arquivo por entrada
   (fragmentos). O que é derivado (dashboard, HISTORY compilado,
   snapshot) é gerado pelo CI a partir da `main` e não é commitado na
   branch.
3. **Ids que não colidem.** Ou o id nasce de algo único (data e hora,
   slug, handle do autor), ou é verificado contra a `main` no CI e
   renumerado por um script antes do merge.
4. **O estado vivo fica fora do repositório.** Quem está fazendo o quê
   agora (claim, lock, "em andamento") muda a cada hora e não deve
   exigir commit na `main`. Isso fica em issues e PRs em rascunho do
   GitHub. O repositório guarda o conhecimento durável: decisões,
   contratos, Second Brain, inventário.
5. **Toda mudança tem uma pessoa responsável.** O agente trabalha em
   nome de alguém. O PR diz quem pediu, quem conduziu e qual agente
   escreveu. A aprovação é sempre de outra pessoa.
6. **Compartilhado no repositório, pessoal fora dele.** Regras, skills,
   permissões seguras e hooks são do projeto. Idioma dos relatórios,
   preferências, memória pessoal do agente, tokens e
   `settings.local.json` são de cada pessoa.

## Inventário: o que muda no kit atual

Prioridade: **P0** sem isso o kit não funciona com duas pessoas; **P1**
necessário para um squad de verdade; **P2** melhora, pode esperar.

### Modelo de pessoas e decisões

| Peça atual | O que assume hoje | O que muda | Prio |
| --- | --- | --- | --- |
| O placeholder `OWNER` e "o owner" em `AGENTS.md`, skills e docs | Uma pessoa decide, supervisiona e aprova | Novo `docs/team.md`: membros (handle do GitHub, papel, áreas, idioma de relatório, fuso). Papéis: **decisor de produto** (escopo e metas), **donos de área** (arquitetura e decisões técnicas da área), **mantenedores do kit**, **colaboradores**. O texto fala em "o responsável pela área" e "quem pediu a tarefa" | P0 |
| Regra 3, "Who decides" | Owner decide escopo, conflitos e fronteiras; agente decide o resto e registra como "assumed" | Matriz de direitos de decisão por área em `team.md`. Uma decisão assumida por um agente é **confirmada pelo dono da área**, não pelo time inteiro. Conflito com uma decisão de outra área vai ao dono daquela área | P0 |
| `report-to-owner` | Relata a uma pessoa, num idioma | `report-to-requester`: relata a quem pediu, no idioma dela (de `team.md`), e marca no PR quem mais precisa saber (donos das áreas tocadas) | P1 |
| `interview-owner` | Entrevista o dono do projeto | `interview-stakeholder`: entrevista quem pediu, e leva ao decisor só o que é de escopo | P2 |
| `write-setup-wizard` | Passos que só o owner pode dar | Separa os passos **do projeto** (uma vez, mantenedor: secrets, ruleset) dos passos **de cada membro** (uma vez por máquina: `gh auth`, agente, hooks) | P1 |
| Idioma: os placeholders `OWNER_LANGUAGE` e `REPO_LANGUAGE` | Um idioma de relatório | Idioma do repositório continua único (decisão do projeto). Idioma do relatório é por pessoa | P1 |

### Registros e ids

| Peça atual | Problema num time | O que muda | Prio |
| --- | --- | --- | --- |
| `docs/decisions.md` (tabela única, `D-nnn`) | Duas branches criam `D-007` e editam a mesma tabela | Um arquivo por decisão, no formato ADR: `docs/decisions/D-007-slug.md`, com status `Proposed → Accepted → Superseded by D-nnn`, área, quem decidiu e quem foi consultado. A tabela vira índice gerado. Id checado contra a `main` no CI, `scripts/ids.py next` e `renumber` resolvem colisão | P0 |
| `docs/project-log.md` (timeline única) | Todo PR insere no mesmo lugar | Fragmentos: `docs/log/2026-12-02-handle-slug.md` por conjunto de tarefas. O log legível é gerado na `main`. As seções narrativas (por que o projeto existe, onde está) continuam num arquivo editado só pelo decisor | P0 |
| `HISTORY.md` ("Changes since" no topo) | Todo PR edita as mesmas linhas | Fragmentos no estilo changesets/towncrier: `changes/PR-slug.md` com uma linha `Added:`/`Fixed:`. Compilados no release | P0 |
| `docs/inventory/*.tsv` | Dois PRs mudam status de linhas vizinhas ou criam o mesmo `F-nnn` | Manter TSV (é bom para grep e para o dashboard), com: `.gitattributes` `merge=union` só para TSVs de append, uma trilha (arquivo) por área para que cada área edite o seu, id checado no CI. Mudar status de uma linha alheia exige a área dona no CODEOWNERS | P0 |
| `docs/backlog/deferred.tsv` (`B-nnn`) | Mesmo problema de id e de append | Mesmo tratamento do inventário. Coluna nova `owner` (handle) para que a linha tenha dono | P0 |
| `docs/lessons.md` (`L-nnn`) | Idem | Um arquivo por lição ou TSV com `merge=union`. Uma lição que muda `AGENTS.md` precisa de revisão de mantenedor do kit | P1 |
| `docs/dashboard/history.tsv`, `changes.tsv`, `snapshot.tsv` (`--record` em cada PR) | Todo PR reescreve os mesmos arquivos gerados: conflito garantido | Gerados só pelo CI após o merge na `main` (job do `dashboard.yml`), nunca na branch. `check-records.py` deixa de exigir `--record` no PR | P0 |
| `docs/dashboard/sessions.tsv` (hook `Stop` grava a cada turno) | Cada sessão de cada pessoa reescreve o arquivo; além disso expõe métricas pessoais | Fora do repositório por padrão (gravado localmente). Opt-in: cada pessoa publica um resumo agregado em `docs/dashboard/sessions/<handle>.tsv`. Isso é uma decisão de cultura do time, não técnica (D-008) | P0 |
| `docs/dashboard/reviews.tsv` (gravado pelo `review.py record`) | Append concorrente | `merge=union`, ou gravado pelo CI a partir do comentário de revisão | P1 |
| `docs/security/findings.tsv` | Append concorrente e informação sensível | Mesmo tratamento; achados críticos ficam em GitHub Security Advisories privados, o TSV só referencia | P1 |
| `docs/brain/` | Já é um arquivo por nota, o que é ótimo | Regra de dono por nota (campo `owner:` ou CODEOWNERS por pasta). "Reescreva, não anexe" fica perigoso com dois escritores: a reescrita de uma nota alheia pede revisão do dono | P1 |

### Garantia: hooks, CI e GitHub

| Peça atual | Problema num time | O que muda | Prio |
| --- | --- | --- | --- |
| `review.py gate` em hooks de cada agente | Só funciona onde o hook está instalado e confiado; Pi e pessoas só recebem aviso | O gate vira **check obrigatório no CI**: o PR precisa de uma revisão registrada para o commit de cabeça. O hook continua, como aviso antecipado | P0 |
| `pre-push` escrito por `init-project.sh` | Só existe na máquina de quem criou o projeto | Hooks versionados em `.githooks/` e `git config core.hooksPath .githooks` feito pelo comando de entrada de membro (`join`) | P1 |
| `setup-github.sh`: ruleset com 0 aprovações, bypass do admin | Correto para uma pessoa que não pode aprovar o próprio PR. Num time, deixa passar sem segundo olhar | Modo time: **1 aprovação de outra pessoa**, CODEOWNERS obrigatório, aprovação descartada em push novo, "última push aprovada por outra pessoa", sem bypass para admins, branch deletada após merge, squash merge | P0 |
| `.github/CODEOWNERS` com um único dono para `.github/`, scripts de revisão | Um dono só | Gerado a partir de `docs/team.md` (`scripts/team.py codeowners`): áreas do código por dono, kit (`AGENTS.md`, `.claude/`, `scripts/`, `.github/`) pelos mantenedores do kit | P0 |
| Sem fila de merge | Com ids checados contra a `main` e registros gerados, dois PRs verdes podem quebrar a `main` juntos | **Merge queue** do GitHub, ou "exigir branch atualizada". Com squad pequeno, a segunda opção basta | P1 |
| `review.yml` com o token do plano Claude do owner | O plano pessoal de uma pessoa paga a revisão de todos, e o token é dela | Chave de API da organização (`ANTHROPIC_API_KEY`) ou conta de serviço. Decisão de custo do decisor (D-009) | P1 |
| GitHub Free sem rulesets em repositório privado | Num time, sem ruleset não há garantia nenhuma | Requisito explícito do modo time: organização com GitHub Team, ou repositório público. `install.sh --team` recusa seguir sem isso, ou avisa em vermelho | P0 |
| Atribuição de commits | O agente commita como a pessoa; não fica claro qual agente escreveu | Trailers obrigatórios no commit/PR: `Agent: claude-code/opus-5.5`, `Requested-by: @handle`. O template de PR pede os dois. Check no CI | P1 |

### Agentes e máquinas diferentes

| Peça atual | Problema num time | O que muda | Prio |
| --- | --- | --- | --- |
| `.agents/skills` e `.pi/skills` são symlinks | No Windows sem `core.symlinks` (padrão), viram arquivos de texto e os agentes não acham as skills. Você tem uma máquina Windows | O `join` checa e conserta; o CI checa que os links existem; alternativa sem symlink: gerar cópias com `scripts/sync-agents.py` e checar no CI que estão iguais | P0 |
| Sem `.gitattributes` | Clone no Windows com `autocrlf` quebra os scripts bash com `\r` | `.gitattributes` com `* text=auto eol=lf` e `*.sh text eol=lf` | P0 |
| Python 3.11+, `gh`, `ocr` CLI, versões soltas | Cada máquina com uma versão; resultados diferentes no gate | Versões fixadas (`.tool-versions` ou `mise.toml`), e de preferência um `devcontainer.json` para quem quiser ambiente idêntico. `ocr` com versão fixada igual à do CI | P1 |
| `.codex/hooks.json` precisa de confiança por máquina | Cada membro precisa lembrar | O `join` lista o que cada agente instalado exige e o `status.py` avisa quando um hook do agente atual não está ativo | P1 |
| Paridade de agentes descrita em `kit.md` | A tabela existe, mas não há check | Matriz de paridade testada no CI do kit: para cada agente suportado, o arquivo de hooks existe e aponta para os mesmos scripts | P2 |
| `AGENTS.md` + `CLAUDE.md` + `copilot-instructions.md` | Já é agente-agnóstico | Mantém. Acrescenta `AGENTS.local.md` (gitignored) para preferências pessoais, lido depois do `AGENTS.md` e nunca contra ele | P1 |
| Permissões em `.claude/settings.json` | Compartilhadas, ok | Regra: o que é do projeto vai no `settings.json` revisado por mantenedor; o pessoal vai em `settings.local.json`. Nunca `--dangerously-skip-permissions` em regra compartilhada | P1 |

### Instalação e atualização do kit

| Peça atual | Problema num time | O que muda | Prio |
| --- | --- | --- | --- |
| `install.sh new` / `existing` | Instala o projeto, não o membro | Novo `install.sh join`: clona (ou usa o clone), configura `core.hooksPath`, symlinks, `gh auth`, ferramentas, defaults pessoais, sem tocar em nenhum arquivo versionado | P0 |
| `update-from-template` rodado por "o owner" | Dois membros atualizando o kit em branches diferentes, com versões diferentes | Um mantenedor do kit atualiza, num PR só. CI checa que `docs/kit.md` declara a versão e que os arquivos do kit batem com ela. Skill de atualização vira restrita ao papel de mantenedor | P1 |
| `user-level/owner-defaults.md` | Defaults de uma pessoa para novos projetos | Continua, mas vira "member defaults": idioma, fuso, handle. Nunca sobrepõe o que o projeto definiu | P2 |
| `status.py` | Estado do projeto | Acrescenta o estado do **time**: PRs abertos que tocam os mesmos arquivos ou linhas do inventário que a branch atual, decisões `Proposed` esperando a área desta pessoa, claims sem atividade há mais de N dias | P1 |

## O que é novo

### Documentos

| Documento | Para quê | Prio |
| --- | --- | --- |
| `docs/team.md` | Membros, papéis, áreas, matriz de decisão, idioma e fuso de cada um. Fonte do CODEOWNERS | P0 |
| `docs/decisions/` (ADRs) | Uma decisão por arquivo, com status, área, decisor e consultados | P0 |
| `docs/contracts/` | Contratos entre áreas: esquemas de API (OpenAPI, JSON Schema, protobuf), eventos, interfaces de módulo. Versionados, com dono e com teste de contrato | P1 |
| `docs/working-agreements.md` | Acordos do time, curtos: tamanho de PR, tempo de resposta de revisão, limite de trabalho em andamento por pessoa, definição de pronto | P1 |
| `docs/conventions.md` (ou seção do CONTRIBUTING) | Branch (`handle/S-012-slug`), commit (imperativo, ≤72, trailers), PR (template), labels | P0 |

### Skills

| Skill | Momento | Prio |
| --- | --- | --- |
| `join-project` | Uma pessoa, máquina ou agente novo entra no projeto | P0 |
| `claim-work` | Antes de começar: escolhe uma issue, se atribui, abre PR em rascunho como claim, checa se outro PR aberto já toca a mesma área | P0 |
| `sync-with-main` | Antes de pedir revisão e quando a `main` andou: rebase, resolve conflito dos registros pelas regras (union, renumerar ids), roda as checagens | P0 |
| `propose-decision` (substitui parte de `record-decision`) | Uma decisão é proposta como ADR `Proposed`, o dono da área é marcado, e o trabalho segue no que não depende dela | P0 |
| `review-peer-change` | Revisar o PR de outra pessoa (humano ou agente): diferente de revisar o próprio, foca em contrato, decisão e área alheia | P1 |
| `handoff-work` | Passar trabalho de uma pessoa ou agente para outro: nota de passagem no PR (estado, próximos passos, o que não foi checado) | P1 |
| `change-contract` | Mudar um contrato: expand-contract, avisar os consumidores (CODEOWNERS da área), versão | P1 |
| `release` | Quem faz release, compilação dos fragmentos de HISTORY, tag | P2 |

Skills que mudam: `plan-task-set` (checa claims e PRs sobrepostos),
`close-task-set` (escreve fragmentos, não roda `--record`),
`record-decision` (ADR e matriz de decisão), `report-to-owner`,
`interview-owner`, `write-setup-wizard`, `update-from-template` (só
mantenedor), `capture-lesson` (lição que muda o kit passa por
mantenedor), `start-project` (cria `team.md` e o ruleset de time).

### Scripts e checks do CI

| Script / check | Faz | Prio |
| --- | --- | --- |
| `scripts/ids.py` (`next`, `check`, `renumber`) | Próximo id livre olhando `origin/main` e os PRs abertos; falha no CI se o id já existe na `main`; renumera e corrige as citações | P0 |
| `scripts/fragments.py` | Monta HISTORY e project log a partir dos fragmentos; valida o formato | P0 |
| `scripts/team.py` | Valida `team.md`, gera CODEOWNERS, responde "quem decide sobre este caminho/área" para o agente | P0 |
| `scripts/overlap.py` | Lista PRs abertos que tocam os mesmos arquivos ou linhas do inventário da branch atual (via `gh api`) | P1 |
| Check `review-recorded` no CI | Substitui o gate local como garantia | P0 |
| Check `records` no CI | Fragmento de HISTORY e de log presente; ids válidos; nenhum arquivo gerado na branch | P0 |
| Check `contracts` | Testes de contrato e compatibilidade de esquema contra a `main` | P1 |
| Check `kit-version` | Os arquivos do kit batem com a versão declarada | P1 |
| Job pós-merge | Regenera dashboard, índice de decisões, log e snapshot na `main` e publica | P0 |

## Padrões de projeto que favorecem trabalho em paralelo

Estes valem para o software que o squad constrói, e entram em
`docs/engineering.md` do modo time. O critério é um só: **duas pessoas
mexendo em partes diferentes não devem editar o mesmo arquivo nem
quebrar uma à outra sem aviso.**

- **Fatias verticais por funcionalidade** (vertical slice) ou **monólito
  modular**: cada área é uma pasta com dono no CODEOWNERS, em vez de
  camadas horizontais (`controllers/`, `services/`) que todo mundo toca.
- **Portas e adaptadores**: o kit já pede "lógica separada de entrada e
  saída". No time, as portas são o contrato entre áreas.
- **Contract-first**: o esquema da API ou do evento é escrito e revisado
  antes do código dos dois lados, com teste de contrato.
- **Expand-contract (parallel change)** para mudar interfaces, esquemas
  e banco: adiciona o novo, migra os consumidores, remove o velho, cada
  passo num PR que não quebra ninguém.
- **Trunk-based com branches curtas e feature flags**: PR pequeno, merge
  em um ou dois dias, funcionalidade incompleta escondida atrás de flag.
  Branch longa é a maior fonte de conflito num time com agentes, porque
  agentes produzem muito código rápido.
- **Sem registros centrais editados à mão**: arquivo de rotas, container
  de injeção, enum gigante, `index.ts` que reexporta tudo. Use
  descoberta automática ou registro por módulo.
- **Migrações com id por timestamp**, nunca sequencial. É o mesmo
  problema dos `D-nnn`.
- **Código gerado determinístico**, ou não commitado.

## Onde ser rígido e onde ser leve

| Rígido (check ou regra do GitHub) | Leve (critério de cada um) |
| --- | --- |
| O que entra na `main`: CI verde, revisão de outra pessoa, CODEOWNERS | Como a pessoa trabalha dentro da branch |
| Formato dos registros, ids, fragmentos | Quanto planejar e especificar antes, dentro do que a regra 8 pede |
| Contratos entre áreas e suas mudanças | Que agente, que modelo, que editor |
| Quem decide sobre cada área | Commits intermediários, rascunhos, experimentos |
| Segredos, licenças, segurança | Notas do Second Brain na área da própria pessoa |
| Versão do kit e das ferramentas do CI | Preferências pessoais em `AGENTS.local.md` |

## Plano sugerido

Os itens estão no [inventário](inventory/squad.tsv) e as fases no
[roadmap](roadmap.md). Em resumo:

1. **S0, fundação**: `team.md`, ruleset de time, CODEOWNERS gerado,
   `.gitattributes`, symlinks, gate de revisão no CI.
2. **S1, registros sem conflito**: ADRs, fragmentos, `ids.py`, dashboard
   gerado pós-merge, `sessions.tsv` fora do repositório.
3. **S2, coordenação**: `claim-work`, `sync-with-main`, `overlap.py`,
   `handoff-work`, estado do time no `status.py`.
4. **S3, decisões e contratos**: matriz de decisão, `propose-decision`,
   `docs/contracts/`, `change-contract`, padrões em `engineering.md`.
5. **S4, agentes e máquinas**: `join`, versões fixadas, devcontainer,
   paridade testada.
6. **S5, piloto**: duas ou três pessoas, com agentes diferentes, num
   projeto real por duas semanas. Cada atrito vira uma lição e um check.

S0 e S1 são o mínimo para duas pessoas trabalharem sem brigar com o
git. Eu não começaria S3 antes do piloto de S0 a S2: a forma certa da
matriz de decisão aparece no uso.

## Perguntas em aberto

Cada uma tem a resposta que assumi, registrada como decisão
"assumed, not contested".

1. **Tamanho do squad.** Assumi de 2 a 8 pessoas (D-005). Acima disso,
   mais de um repositório ou mais formalidade de área.
2. **Um decisor de produto ou vários?** Assumi um decisor de produto e
   donos por área técnica (D-006).
3. **Conta do GitHub.** Assumi organização com GitHub Team, porque
   repositório privado no Free não tem ruleset (D-007).
4. **Quem paga a revisão automática.** Assumi chave de API da
   organização, não o plano pessoal de alguém (D-009).
5. **Métricas de sessão no repositório.** Assumi opt-in e agregado
   (D-008).
6. **Modo time no mesmo kit, não um kit novo.** Assumi o modo time
   (D-004). Se você preferir um repositório separado, o inventário serve
   igual, só muda onde cada peça vai morar.
7. **Idioma do repositório deste projeto.** Assumi pt-BR, como pedido
   na instalação (D-010). Se a intenção é levar o resultado para o
   `brahm/project-kit`, que é em inglês, o código e os docs do kit
   precisam ser em inglês; só este documento de análise ficaria em
   português.
