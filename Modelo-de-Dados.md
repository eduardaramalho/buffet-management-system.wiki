# Modelo de Dados

Banco relacional **MySQL 8**, com schema e migrations gerenciados pelo **Prisma 7**. A fonte da verdade é o arquivo [`apps/backend/prisma/schema.prisma`](https://github.com/eduardaramalho/buffet-management-system/blob/main/apps/backend/prisma/schema.prisma).

## Diagrama entidade-relacionamento

```mermaid
erDiagram
    users ||--o{ user_roles : possui
    roles ||--o{ user_roles : atribuido
    roles ||--o{ role_permissions : concede
    permissions ||--o{ role_permissions : compoe
    users ||--o{ refresh_tokens : possui
    users ||--o{ audit_logs : executa

    clients ||--o{ events : contrata
    users ||--o{ events : cria
    events |o--o{ events : replicado_de
    events ||--o{ event_services : inclui
    services ||--o{ event_services : contratado_em

    users ||--o{ teams : cria
    teams ||--o{ team_members : agrupa
    collaborators ||--o{ team_members : participa
    events ||--o{ event_teams : recebe
    teams ||--o{ event_teams : alocada_em

    users ||--o{ rules : cria
    rules ||--o{ rule_resource_requirements : exige
    rules ||--o{ rule_task_templates : define
    rules ||--o{ rule_applications : aplicada_em
    events ||--o{ rule_applications : recebe

    events ||--o{ tasks : possui
    teams |o--o{ tasks : executa
    rules |o--o{ tasks : origina
    tasks |o--o{ tasks : copiada_de
    tasks ||--o{ task_comments : recebe
    users ||--o{ task_comments : escreve

    clients {
        char36 id PK
        enum type "PF ou PJ"
        varchar name
        varchar document UK "sem pontuação"
        varchar email
        varchar phone
        datetime deleted_at
    }
    events {
        char36 id PK
        varchar name
        datetime event_date
        datetime end_date
        varchar location
        enum service_type
        int guests_count
        enum status
        char36 client_id FK "obrigatório"
        char36 source_event_id FK "evento de origem (replicação)"
        char36 created_by_id FK
        datetime deleted_at
    }
    services {
        char36 id PK
        varchar name
        bool is_custom
        datetime deleted_at
    }
    event_services {
        char36 event_id PK
        char36 service_id PK
        varchar custom_label
    }
    teams {
        char36 id PK
        varchar name
        enum specialty
        enum status
        datetime deleted_at
    }
    collaborators {
        char36 id PK
        varchar name
        varchar position
        enum status
        datetime deleted_at
    }
    team_members {
        char36 team_id PK
        char36 collaborator_id PK
        bool is_leader
    }
    event_teams {
        char36 event_id PK
        char36 team_id PK
        datetime assigned_at
        char36 assigned_by_id FK
    }
    rules {
        char36 id PK
        varchar name
        bool is_active
        json condition_service_type_in
        int condition_min_guests
        int condition_max_guests
        json condition_required_service_ids
        datetime deleted_at
    }
    rule_resource_requirements {
        char36 id PK
        char36 rule_id FK
        enum specialty
        int min_quantity
    }
    rule_task_templates {
        char36 id PK
        char36 rule_id FK
        varchar title
        int days_before_event
        enum specialty "equipe responsável"
    }
    rule_applications {
        char36 id PK
        char36 event_id FK "UK com rule_id"
        char36 rule_id FK
        datetime applied_at
    }
    tasks {
        char36 id PK
        char36 event_id FK
        varchar title
        text description
        datetime due_date
        datetime completed_at
        enum status
        char36 assigned_team_id FK
        datetime assigned_at
        char36 source_rule_id FK
        char36 source_task_id FK "tarefa de origem (replicação)"
        datetime deleted_at
    }
    task_comments {
        char36 id PK
        char36 task_id FK
        char36 author_id FK
        text body
        datetime created_at
        datetime deleted_at
    }
    users {
        char36 id PK
        varchar name
        varchar email UK
        varchar password_hash
        bool is_active
        bool must_change_password
        datetime temp_password_expires_at
        datetime deleted_at
    }
    roles {
        char36 id PK
        varchar name UK
        bool is_protected
    }
    permissions {
        char36 id PK
        varchar key UK
    }
    audit_logs {
        char36 id PK
        char36 user_id FK
        varchar action
        varchar entity
        char36 entity_id
        json changes
        datetime created_at
    }
```

`user_roles`, `role_permissions` e `refresh_tokens` aparecem apenas nos relacionamentos para não poluir o diagrama. Os tipos `char36` representam UUIDs.

## Entidades por domínio

| Domínio | Tabelas | Observações |
|---|---|---|
| Acesso | `users`, `roles`, `permissions`, `user_roles`, `role_permissions`, `refresh_tokens` | Refresh tokens guardados apenas como hash. `must_change_password` e `temp_password_expires_at` controlam a senha temporária. Papel protegido (`is_protected`) para o `admin`. |
| Clientes | `clients` | Documento único global, inclusive entre excluídos. |
| Eventos | `events`, `services`, `event_services` | Serviços em catálogo N:N, com rótulo livre para o item "Outro". `source_event_id` guarda a linhagem da replicação. |
| Equipes | `teams`, `collaborators`, `team_members`, `event_teams` | Colaborador não é usuário. `event_teams` guarda quem alocou e quando. |
| Motor de regras | `rules`, `rule_resource_requirements`, `rule_task_templates`, `rule_applications` | `rule_applications` é a tabela de controle de idempotência. |
| Operação | `tasks`, `task_comments` | Origem `REGRA` (`source_rule_id` preenchido) ou `MANUAL`. `source_task_id` indica a tarefa manual copiada na replicação. Comentários ligados à tarefa e ao autor, só com inclusão nesta versão. |
| Auditoria | `audit_logs` | Histórico de execução de todos os módulos. |

## Enumerações

| Enum | Valores |
|---|---|
| `EventType` | CASAMENTO, ANIVERSARIO, FORMATURA, CORPORATIVO, CONFRATERNIZACAO, BATIZADO, OUTRO |
| `EventStatus` | PLANEJAMENTO, CONFIRMADO, EM_ANDAMENTO, CONCLUIDO, CANCELADO |
| `ClientType` | PF, PJ |
| `TeamSpecialty` | COZINHA, SALAO, BAR, DECORACAO, LIMPEZA, CERIMONIAL, OUTRO |
| `TeamStatus` | ATIVA, INATIVA |
| `CollaboratorStatus` | ATIVO, INATIVO |
| `TaskStatus` | PENDENTE, EM_ANDAMENTO, CONCLUIDA, CANCELADA |

## Decisões de modelagem

| Decisão | Motivo |
|---|---|
| **UUID** como chave primária (`CHAR(36)`) | Identificadores não sequenciais não expõem volume de dados nem permitem enumeração pela API. |
| **Soft delete** (`deleted_at`) nas entidades de negócio | Preserva o histórico de execução, os relatórios e a auditoria. Índices em `deleted_at` mantêm as consultas padrão rápidas. |
| **Serviço como catálogo**, e não enum | Novos serviços sem novo deploy e relatórios por serviço ([ADR 0001](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0001-eventos-servicos-e-status.md)). |
| **Condições da regra embutidas** na própria tabela `rules` (listas em JSON) | Uma regra tem exatamente um conjunto de condições; uma tabela separada não traria ganho de cardinalidade. |
| **`rule_applications` com chave única** `(event_id, rule_id)` | Garante no banco a idempotência do motor ([ADR 0003](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0003-task-de-alerta-e-idempotencia-do-motor-de-regras.md)). |
| **`tasks.assigned_team_id` e `source_rule_id` anuláveis** | Tarefas de alerta não têm equipe; tarefas manuais não têm regra de origem. |
| **`tasks.assigned_at` e `completed_at`** | Alimentam os indicadores de tempo de atribuição e pontualidade dos relatórios. |
| **`events.client_id` obrigatório (`NOT NULL`)** | Migração em duas etapas (*expand/contract*): a coluna nasceu anulável em `add_clients`, para os eventos legados, e virou `NOT NULL` em `require_event_client`, depois que todo evento passou a ter cliente ([ADR 0005](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0005-cadastro-de-clientes.md)). |
| **Comentários em tabela própria** (`task_comments`), com `deleted_at` já criado | Um comentário tem autor e data próprios e uma tarefa tem vários. A coluna de soft delete segue o padrão do projeto para quando a exclusão de comentários existir. `ON DELETE CASCADE` a partir da tarefa e `RESTRICT` a partir do autor ([ADR 0017](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0017-quadro-de-tarefas-arraste-e-comentarios.md)). |
| **`ON DELETE RESTRICT`** nas referências de histórico (criador e autor, cliente do evento, equipe alocada, regra aplicada, serviço contratado) | Impede que uma exclusão física acidental apague o histórico dependente. As exceções são deliberadas: `tasks.assigned_team_id` e `tasks.source_rule_id` usam `SET NULL`, e as tabelas filhas (serviços e equipes do evento, tarefas, requisitos e modelos da regra, comentários) usam `CASCADE` a partir do registro pai. Como tudo usa soft delete, esses comportamentos só valem para uma exclusão física. |
| **Autorrelacionamentos `source_event_id` e `source_task_id`** (anuláveis, `RESTRICT`) | Linhagem da replicação consultável nos dois sentidos: de onde veio a réplica e quais eventos foram criados a partir de um evento ([ADR 0008](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0008-replicacao-de-eventos.md)). |
| **`rule_task_templates.specialty` anulável** | Liga o modelo de tarefa à equipe responsável; nulo mantém a tarefa como lembrete geral, sem equipe ([ADR 0010](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0010-atribuicao-automatica-de-tarefas.md)). |
| **Nome de serviço único só entre ativos**, validado na aplicação | Um índice único impediria recriar o nome de um serviço excluído logicamente ([ADR 0009](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0009-gestao-do-catalogo-de-servicos.md)). |

## Migrations

As migrations ficam em `apps/backend/prisma/migrations` e são aplicadas em ordem:

| Migration | Conteúdo |
|---|---|
| `20260819171423_init_auth` | Usuários, papéis, permissões, tokens e auditoria |
| `20260907175749_add_events` | Eventos, catálogo de serviços e vínculo N:N |
| `20260907192814_add_teams_and_collaborators` | Equipes, colaboradores, membros e alocação |
| `20260921190000_add_role_protection` | Papel protegido (`is_protected`) |
| `20260928175844_add_rules_module` | Regras, requisitos de equipe e modelos de tarefa |
| `20261002173726_add_tasks_and_rule_applications` | Tarefas e controle de idempotência |
| `20261006120000_add_task_completed_at` | Data de conclusão da tarefa |
| `20261021170000_add_task_assigned_at` | Data de atribuição da equipe à tarefa |
| `20261021200000_add_clients` | Clientes e vínculo com eventos |
| `20261023180000_add_event_replication` | Linhagem de replicação em eventos e tarefas |
| `20261025180000_add_task_template_specialty` | Especialidade responsável no modelo de tarefa |
| `20261028120000_admin_password_reset` | Senha temporária e troca obrigatória em `users`; remove `password_reset_tokens` |
| `20261103210000_require_event_client` | Torna `events.client_id` obrigatório (etapa *contract* do ADR 0005) |
| `20261108200000_add_task_comments` | Comentários de tarefa (`task_comments`) |

Para **aplicar** as migrations em desenvolvimento, use `npx prisma migrate deploy`. Para **criar** uma migration nova depois de alterar o `schema.prisma`, use `npx prisma migrate dev --name <nome>` com um usuário que possa criar o *shadow database* (por exemplo, o root do MySQL do modo de desenvolvimento); com o usuário da aplicação (`MYSQL_USER`) o comando falha com P3014. Em produção, o contêiner do backend executa `npx prisma migrate deploy` antes de iniciar (`docker-entrypoint.sh`).

A migration `require_event_client` exige que nenhum evento, inclusive os excluídos, tenha `client_id` nulo; o próprio arquivo traz a consulta de conferência.
