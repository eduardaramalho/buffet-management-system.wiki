# Casos de Uso

## Diagrama de casos de uso

Os atores são o **Administrador**, o **Gestor** (quem organiza a operação; na prática recebe as permissões que o administrador definir) e o **Sistema**, que executa o motor de regras quando um evento é confirmado.

```mermaid
flowchart LR
    admin(["👤 Administrador"])
    gestor(["👤 Gestor"])
    sistema(["⚙️ Sistema<br/>(motor de regras)"])

    subgraph EventosPro
        direction TB
        uc1(["UC01 Autenticar-se"])
        uc2(["UC02 Gerenciar usuários e papéis"])
        uc3(["UC03 Gerenciar clientes"])
        uc4(["UC04 Cadastrar evento"])
        uc5(["UC05 Gerenciar equipes e colaboradores"])
        uc6(["UC06 Alocar equipe ao evento"])
        uc7(["UC07 Cadastrar regra"])
        uc8(["UC08 Confirmar evento"])
        uc9(["UC09 Gerar tarefas e alocar equipes"])
        uc10(["UC10 Reaplicar regras"])
        uc11(["UC11 Gerenciar tarefas"])
        uc12(["UC12 Acompanhar evento"])
        uc13(["UC13 Consultar dashboard"])
        uc14(["UC14 Gerar e exportar relatórios"])
        uc15(["UC15 Replicar evento"])
        uc16(["UC16 Gerenciar catálogo de serviços"])
    end

    admin --- uc1 & uc2 & uc7 & uc14 & uc15 & uc16
    gestor --- uc1 & uc3 & uc4 & uc5 & uc6 & uc8 & uc10 & uc11 & uc12 & uc13
    uc8 -. "«include»" .-> uc9
    uc10 -. "«include»" .-> uc9
    uc15 -. "«extend»" .-> uc4
    uc9 --- sistema
    admin -. "herda os casos do gestor" .-> gestor
```

## Descrição dos principais casos de uso

### UC04 Cadastrar evento

| | |
|---|---|
| **Ator** | Gestor (permissão `events:create`) |
| **Pré-condições** | Usuário autenticado. Cliente cadastrado e ativo. |
| **Pós-condições** | Evento criado em Planejamento, com serviços vinculados e registro `EVENT_CREATED` na auditoria. |

**Fluxo principal**

1. O gestor acessa *Eventos* e clica em *Novo evento*.
2. Informa cliente, nome, data e hora de início (e opcionalmente de término), local, tipo de evento, número de convidados e observações.
3. Seleciona os serviços contratados no catálogo.
4. O sistema valida os dados e grava o evento com status Planejamento.
5. O sistema exibe o evento na lista e permite abrir a Central do evento.

**Fluxos alternativos**

- **FA1 Cliente inexistente ou excluído:** o sistema recusa o cadastro e informa o motivo.
- **FA2 Serviço "Outro" sem rótulo:** o sistema exige o rótulo personalizado.
- **FA3 Dados inválidos** (data inválida, convidados acima de 5.000, campos obrigatórios vazios): o sistema responde 422 e destaca os campos.

### UC06 Alocar equipe ao evento

| | |
|---|---|
| **Ator** | Gestor (permissão `teams:assign-event`) |
| **Pré-condições** | Evento em Planejamento, Confirmado ou Em andamento. Equipe ativa. |
| **Pós-condições** | Vínculo `EventTeam` criado com data e autor da alocação. |

**Fluxo principal**

1. O gestor acessa *Equipes* e escolhe a equipe.
2. Seleciona o evento e confirma a alocação.
3. O sistema verifica a sobreposição de horários com outros eventos da equipe.
4. O sistema grava a alocação e ela aparece na Central do evento.

**Fluxos alternativos**

- **FA1 Conflito de agenda:** a equipe já está em outro evento no mesmo intervalo. O sistema responde 409 e não aloca.
- **FA2 Equipe inativa ou evento encerrado:** o sistema recusa a alocação.

### UC08 Confirmar evento (inclui UC09)

| | |
|---|---|
| **Ator** | Gestor (permissão `events:update`) |
| **Pré-condições** | Evento em Planejamento. Regras ativas cadastradas (opcional). |
| **Pós-condições** | Evento Confirmado. Tarefas geradas, equipes alocadas e `RuleApplication` registrada para cada regra aplicada. |

**Fluxo principal**

1. Na Central do evento, o gestor confere no painel *Motor de regras* quais regras casam com o evento.
2. O gestor altera o status para Confirmado.
3. O sistema grava a mudança de status (`EVENT_STATUS_CHANGED`).
4. O sistema executa o UC09.
5. A Central do evento passa a exibir as tarefas geradas, as equipes alocadas e as regras aplicadas.

**Fluxos alternativos**

- **FA1 Nenhuma regra casa:** o evento é confirmado sem tarefas geradas. O gestor pode criar tarefas manualmente (UC11).
- **FA2 Falha no motor:** a confirmação é mantida, o erro é registrado em log e o gestor pode reprocessar pelo UC10.

### UC09 Gerar tarefas e alocar equipes

| | |
|---|---|
| **Ator** | Sistema |
| **Disparo** | Confirmação do evento (UC08) ou reaplicação manual (UC10) |

**Fluxo principal**

1. O sistema avalia todas as regras ativas contra o tipo do evento, o número de convidados e os serviços contratados.
2. Para cada regra que casa e ainda não foi aplicada ao evento, em uma transação:
   1. Para cada equipe exigida, aloca equipes ativas da especialidade sem conflito de agenda até atingir a quantidade mínima.
   2. Cria uma tarefa para cada modelo da regra, com prazo igual à data do evento menos os dias do modelo. Se o modelo indicar uma especialidade, atribui a tarefa à equipe ativa dessa especialidade alocada ao evento que tiver menos tarefas em aberto.
   3. Registra a `RuleApplication` da regra no evento.
3. O sistema devolve o resumo: tarefas criadas, tarefas ignoradas, equipes alocadas e alertas gerados.

**Fluxos alternativos**

- **FA1 Falta de equipe:** se não houver equipes suficientes, o sistema cria uma tarefa de alerta sem equipe e continua.
- **FA2 Tarefa já existente:** em um reprocessamento forçado, modelos que já geraram tarefa (em qualquer status, inclusive excluída) são ignorados.
- **FA3 Sem equipe da especialidade alocada:** a tarefa do modelo é criada sem equipe; a falta já é sinalizada pelo alerta do FA1.

Detalhes em [Motor de Regras](Motor-de-Regras).

### UC11 Gerenciar tarefas

| | |
|---|---|
| **Ator** | Gestor (permissões `tasks:*`) |
| **Pré-condições** | Evento não terminal. |
| **Pós-condições** | Tarefa criada, alterada, excluída logicamente ou com novo status, sempre auditada. |

**Fluxo principal**

1. O gestor acessa *Tarefas* e filtra por evento ou status.
2. Cria uma tarefa manual ou edita uma tarefa existente (descrição, prazo, equipe).
3. Atualiza o status para Em andamento e depois para Concluída.
4. O sistema registra a data de conclusão e atualiza o progresso do evento.

**Fluxos alternativos**

- **FA1 Equipe não alocada ao evento:** o sistema recusa a atribuição e orienta a alocar a equipe primeiro.
- **FA2 Alterar título de tarefa gerada por regra:** o sistema recusa, pois o título identifica a tarefa no motor.
- **FA3 Tarefa encerrada:** tarefas Concluídas ou Canceladas não podem ser editadas, excluídas nem reabertas.

### UC14 Gerar e exportar relatórios

| | |
|---|---|
| **Ator** | Administrador (permissão `reports:view`) |
| **Pré-condições** | Usuário autenticado. |
| **Pós-condições** | Relatório exibido ou arquivo baixado. Exportações registradas como `REPORT_EXPORTED`. |

**Fluxo principal**

1. O administrador acessa *Relatórios* e escolhe Eventos, Tarefas ou Desempenho das equipes.
2. Define o período e os filtros.
3. O sistema exibe resumo, gráfico de barras e tabela paginada.
4. O administrador clica em *CSV* ou *PDF* e o arquivo é baixado com todas as linhas do período.

**Fluxos alternativos**

- **FA1 Período inválido ou maior que 366 dias:** o sistema responde 422 e não executa a consulta.
- **FA2 Sem dados no período:** o relatório é exibido vazio e os indicadores aparecem como "Sem dados".

### UC15 Replicar evento

| | |
|---|---|
| **Ator** | Administrador (permissão `events:replicate`) |
| **Pré-condições** | Evento de origem não excluído, em qualquer status. |
| **Pós-condições** | Novo evento em Planejamento, com `sourceEventId` apontando para a origem, serviços, tarefas manuais e equipes escolhidas, gravados em uma transação. Auditoria `EVENT_REPLICATED` na réplica e `EVENT_USED_AS_TEMPLATE` na origem. |

**Fluxo principal**

1. Na Central do evento de origem, o administrador clica em *Replicar evento*.
2. Informa nome e data do novo evento e ajusta, se quiser, cliente, local, tipo, convidados, observações e serviços (pré-preenchidos).
3. O sistema gera a pré-visualização: tarefas manuais da origem com prazos recalculados para a nova data e disponibilidade de cada equipe.
4. Na revisão, o administrador marca ou desmarca tarefas, edita título e prazo, e escolhe as equipes.
5. O sistema valida tudo e cria a réplica.
6. A réplica abre com o selo "Replicado de X"; a origem passa a listá-la em *Eventos criados a partir deste*.

**Fluxos alternativos**

- **FA1 Equipe indisponível na nova data:** o sistema responde 409 listando todas as equipes em conflito e o motivo; a revisão recarrega a disponibilidade sem perder as edições das tarefas.
- **FA2 Cliente ou serviço removido desde a origem:** a pré-visualização avisa e o item precisa ser trocado.
- **FA3 Prazo recalculado no passado:** permitido, com aviso na revisão.

Tarefas geradas por regra não são copiadas: o motor as gera de novo quando a réplica for confirmada (UC08).

### UC16 Gerenciar catálogo de serviços

| | |
|---|---|
| **Ator** | Administrador (permissões `services:*`) |
| **Pós-condições** | Serviço criado, renomeado ou excluído logicamente, com auditoria. |

**Fluxo principal**

1. O administrador acessa *Serviços*, busca e cria um serviço informando o nome.
2. Pode renomear ou excluir serviços existentes.

**Fluxos alternativos**

- **FA1 Nome já usado por serviço ativo:** o sistema responde 409.
- **FA2 Excluir o serviço "Outro":** recusado (400).
- **FA3 Excluir serviço já contratado:** permitido; os eventos mantêm o serviço no histórico e ele deixa de ser oferecido em novos eventos.

## Diagrama de atividades: ciclo de vida do evento

```mermaid
stateDiagram-v2
    [*] --> PLANEJAMENTO: evento cadastrado
    PLANEJAMENTO --> CONFIRMADO: confirmar (dispara o motor de regras)
    PLANEJAMENTO --> CANCELADO
    CONFIRMADO --> EM_ANDAMENTO: iniciar execução
    CONFIRMADO --> CANCELADO: exige motivo
    EM_ANDAMENTO --> CONCLUIDO
    EM_ANDAMENTO --> CANCELADO: exige motivo
    CONCLUIDO --> [*]
    CANCELADO --> [*]
```

A validação da matriz de transições fica no `EventManagementService` ([ADR 0001](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0001-eventos-servicos-e-status.md)), e não apenas na interface.
