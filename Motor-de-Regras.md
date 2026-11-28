# Motor de Regras

O motor de regras é a principal inovação do projeto (RFC, seção 3.1.1). Ele transforma o conhecimento operacional que hoje está na cabeça de gestores e colaboradores em **regras estruturadas**, que geram automaticamente as tarefas e alocam as equipes de cada evento.

> Trata-se de lógica condicional estruturada: cada regra é um conjunto de condições avaliadas de forma determinística. Não há inteligência artificial nem aprendizado de máquina. O mesmo evento, com as mesmas regras, sempre produz o mesmo resultado.

## Anatomia de uma regra

```mermaid
flowchart LR
    subgraph regra["Regra: Casamento grande com bar"]
        direction TB
        cond["<b>SE</b> (condições)<br/>tipo ∈ {CASAMENTO, FORMATURA}<br/>convidados entre 150 e 400<br/>serviços contratados ⊇ {Bar}"]
        req["<b>ENTÃO aloque</b> (requisitos de equipe)<br/>1 equipe de BAR<br/>2 equipes de SALAO"]
        tpl["<b>E gere</b> (modelos de tarefa → equipe responsável)<br/>Confirmar fornecedor de bebidas (10 dias antes) → BAR<br/>Montar mesas (1 dia antes) → SALAO<br/>Briefing geral (sem prazo) → sem equipe"]
        cond --> req --> tpl
    end
```

| Parte | Campos | Regra de avaliação |
|---|---|---|
| Condições | `conditionServiceTypeIn` (lista de tipos), `conditionMinGuests`, `conditionMaxGuests`, `conditionRequiredServiceIds` (lista de serviços) | Todas as condições preenchidas precisam ser verdadeiras (E lógico). Condição vazia ou nula não restringe. Para serviços, o evento precisa ter **todos** os serviços listados. |
| Requisitos de equipe | `RuleResourceRequirement`: especialidade + quantidade mínima (≥ 1) | O motor tenta alocar equipes até atingir a quantidade mínima. |
| Modelos de tarefa | `RuleTaskTemplate`: título (único na regra), descrição, `daysBeforeEvent` (0 a 365 ou nulo), `specialty` opcional (precisa estar entre os requisitos da regra), até 20 por regra | Cada modelo gera uma tarefa com prazo = data do evento − `daysBeforeEvent` dias, atribuída a uma equipe da especialidade indicada. |

Uma regra pode ser desativada sem ser excluída. Somente regras ativas e não excluídas participam da avaliação.

## Duas partes, duas responsabilidades

O motor foi dividido em duas partes para isolar a lógica de decisão (pura e fácil de testar) dos efeitos colaterais (escrita no banco).

| | Parte 1: Avaliação | Parte 2: Execução |
|---|---|---|
| Pergunta que responde | Quais regras se aplicam a este evento? | O que precisa ser criado para este evento? |
| Componentes | `ruleMatcher.ts` (função pura `ruleMatchesEvent`) e `RuleEngineService.evaluate()`, no módulo `rules` | `RuleEngineExecutionService.applyRules()`, no módulo `tasks` |
| Efeitos colaterais | Nenhum | Cria tarefas, aloca equipes, atribui tarefas às equipes, grava auditoria e marcador de idempotência |
| Endpoint | `GET /api/v1/events/:eventId/rule-matches` | `POST /api/v1/events/:eventId/apply-rules` |
| Uso na interface | Painel *Motor de regras* da Central do evento em Planejamento | Disparo automático ao confirmar; botão *Reaplicar* |

## Fluxo de execução

```mermaid
flowchart TD
    start(["Evento confirmado<br/>ou Reaplicar"]) --> load["Carrega evento e serviços contratados"]
    load --> eval["Parte 1: avalia regras ativas<br/>(tipo, convidados, serviços)"]
    eval --> loop{"Próxima regra<br/>que casa?"}
    loop -- não --> fim(["Retorna resumo:<br/>tasksCreated, tasksSkipped,<br/>teamsAutoAssigned, alertsGenerated"])
    loop -- sim --> applied{"Já existe<br/>RuleApplication<br/>(evento, regra)?"}
    applied -- sim --> loop
    applied -- não --> tx["Abre transação"]
    tx --> teams["Para cada requisito de equipe:<br/>conta equipes da especialidade já alocadas<br/>e aloca equipes ATIVAS sem conflito de agenda"]
    teams --> short{"Ainda falta<br/>equipe?"}
    short -- sim --> alert["Cria tarefa de alerta<br/>'Faltam N equipe(s) de X para o evento'<br/>(se ainda não existir)"]
    short -- não --> tasks
    alert --> tasks["Para cada modelo de tarefa:<br/>cria tarefa com prazo relativo e,<br/>se houver especialidade, atribui à equipe<br/>com menos tarefas em aberto no evento<br/>(se ainda não existir)"]
    tasks --> mark["Grava RuleApplication (evento, regra)"]
    mark --> commit["Commit da transação"]
    commit --> loop
```

### Sequência na confirmação

```mermaid
sequenceDiagram
    participant S as EventManagementService
    participant M as RuleEngineExecutionService
    participant E as RuleEngineService
    participant T as EventTeamService
    participant DB as MySQL

    S->>M: applyRules(eventId, actorId)
    M->>E: evaluate(tipo, convidados, serviços)
    E-->>M: regras que casam + requisitos
    loop cada regra ainda não aplicada
        M->>DB: BEGIN
        M->>T: assignTeamToEvent(evento, equipe, tx)
        T-->>M: ok ou conflito (tenta a próxima equipe)
        M->>DB: INSERT tasks (modelos com equipe atribuída e alertas)
        M->>DB: INSERT rule_applications
        M->>DB: COMMIT
    end
    M-->>S: resumo da execução
```

## Garantias

### Idempotência

Uma regra é aplicada **uma única vez** por evento. A tabela `rule_applications` tem chave única `(event_id, rule_id)` e é consultada antes de processar cada regra. Isso permite chamar o motor várias vezes (confirmação automática e botão *Reaplicar*) sem duplicar tarefas ou alocações. Uma regra criada depois da confirmação é processada na próxima reaplicação, sem reprocessar as que já foram aplicadas.

No reprocessamento forçado de uma regra (`forceRuleId`), o motor remove apenas o marcador daquela regra e **completa o que falta**, sem reescrever nada:

| Item | Chave de identidade | Observação |
|---|---|---|
| Tarefa de modelo | `(evento, regra, título)` | Considera tarefas em qualquer status, inclusive canceladas e excluídas logicamente. Por isso o título de uma tarefa gerada não pode ser editado. |
| Alerta de falta de equipe | `(evento, regra, especialidade)` | Evita alertas repetidos para a mesma falta. |

### Atomicidade

Cada regra é aplicada dentro de uma transação (`TransactionRunner`). Se algo falhar depois de criar uma tarefa e antes de gravar o marcador, tudo é desfeito, e a regra continua "não aplicada" para a próxima execução, sem gerar duplicatas.

### Falta de recurso não é erro

Se não houver equipes ativas e livres suficientes, o motor **não** lança exceção: cria uma tarefa de alerta sem equipe e segue. A confirmação de um evento não pode ser bloqueada pela disponibilidade momentânea de equipes, que muda com frequência. O alerta transforma a falta em um item de trabalho visível no quadro de tarefas ([ADR 0003](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0003-task-de-alerta-e-idempotencia-do-motor-de-regras.md)).

### Confirmação desacoplada da execução

A confirmação do evento é gravada e auditada antes do motor rodar. Se o motor falhar, o erro é registrado em log e a confirmação permanece válida; a ausência de `RuleApplication` sinaliza que o evento deve ser reprocessado pelo botão *Reaplicar*.

### Atribuição de cada tarefa à equipe

Quando o modelo indica uma especialidade, a tarefa gerada já nasce com equipe ([ADR 0010](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0010-atribuicao-automatica-de-tarefas.md)):

- candidatas: equipes **ativas** dessa especialidade alocadas ao evento (pelo motor ou manualmente antes da confirmação);
- escolhida: a que tem **menos tarefas em aberto** (Pendente ou Em andamento) no evento, o que distribui a carga quando há mais de uma equipe da mesma especialidade; empate vai para a alocada primeiro;
- sem candidata, a tarefa nasce sem equipe (o alerta de falta de equipe já sinaliza o problema);
- `assignedAt` é preenchido e a auditoria registra `TASK_TEAM_ASSIGNED` com `automatic: true`.

A especialidade só pode ser uma das exigidas pela própria regra, porque é a regra que garante a alocação daquela equipe ao evento.

## Ajustes manuais

A automação não engessa o planejamento (RFC, seção 3.1):

- tarefas geradas podem ter descrição, prazo e equipe alterados, e podem ser canceladas ou excluídas (o título não muda, porque identifica a tarefa no motor);
- tarefas manuais podem ser criadas para particularidades que as regras não preveem (`sourceRuleId` nulo);
- equipes podem ser alocadas ou desalocadas manualmente.

Editar ou remover modelos de uma regra **não altera** tarefas já geradas para eventos anteriores, preservando o histórico.

## Rastreabilidade

Toda ação do motor é auditada e aparece no histórico do evento:

| Ação | Quando |
|---|---|
| `TASK_GENERATED` | Tarefa criada a partir de um modelo ou alerta de falta de equipe |
| `TEAM_AUTO_ASSIGNED` | Equipe alocada automaticamente, com a regra e a especialidade que motivaram |
| `TASK_TEAM_ASSIGNED` (`automatic: true`) | Tarefa gerada atribuída automaticamente a uma equipe |

Os relatórios de tarefas separam a origem `REGRA` da origem `MANUAL`, o que permite comparar o comportamento das tarefas automatizadas com as manuais e alimenta os indicadores da hipótese do trabalho (tarefas esquecidas e tempo de atribuição).

## Limitações conhecidas

- As condições combinam-se apenas por E lógico. Não há OU entre condições nem condições sobre data, local ou cliente.
- O balanceamento da atribuição considera só as tarefas do evento atual, não a carga das equipes em outros eventos no mesmo período.
- Cada modelo aponta para uma única especialidade; tarefas que exigem duas equipes precisam ser divididas em dois modelos.
- A ordem de execução das tarefas é expressa pelo prazo relativo (`daysBeforeEvent`); não há dependência explícita entre tarefas.
- Na **alocação ao evento**, a escolha entre equipes candidatas segue a ordem retornada pelo repositório, sem critério de balanceamento.

## Código e testes

| Arquivo | Conteúdo |
|---|---|
| `apps/backend/src/modules/rules/application/ruleMatcher.ts` | Avaliação pura das condições |
| `apps/backend/src/modules/rules/application/RuleEngineService.ts` | Cadastro, validação e avaliação de regras |
| `apps/backend/src/modules/tasks/application/RuleEngineExecutionService.ts` | Execução (Parte 2) |
| `apps/backend/src/modules/tasks/application/RuleEngineExecutionService.spec.ts` | Testes de idempotência, alertas, reprocessamento e atomicidade |
| `apps/frontend/src/components/RuleForm.tsx` e `validation/ruleSchema.ts` | Formulário da regra em seções, com a mesma validação da API |
| `apps/e2e/tests/jornada-evento.spec.ts` | Criação de regra e geração de tarefas no navegador |
