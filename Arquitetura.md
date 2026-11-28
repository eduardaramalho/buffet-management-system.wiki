# Arquitetura

O EventosPro é um **monólito modular** em arquitetura cliente-servidor de três camadas: uma SPA em React conversa com uma API REST versionada (`/api/v1`) em Node.js, que persiste os dados em MySQL. Dentro da API, cada módulo de negócio segue a **Clean Architecture** (domínio, aplicação, infraestrutura e apresentação). Em produção, tudo roda em contêineres Docker em uma VM Linux na Microsoft Azure, atrás do proxy Caddy com HTTPS.

A documentação segue o modelo **C4** nos três primeiros níveis: contexto, contêineres e componentes.

## Nível 1: Contexto

Quem usa o sistema e com o que ele se relaciona.

```mermaid
flowchart TB
    admin["👤 Administrador<br/><i>Dono do buffet: tudo o que o gestor faz<br/>e a gestão de papéis e permissões</i>"]
    gestor["👤 Gestor<br/><i>Cadastra clientes, eventos, equipes e regras,<br/>acompanha a execução e os relatórios</i>"]
    colab["👤 Colaborador<br/><i>Consulta eventos e tarefas,<br/>move o status e comenta</i>"]
    sistema["<b>EventosPro</b><br/><i>Gestão de serviços e planejamento<br/>operacional de eventos de buffet</i>"]
    monitor["Prometheus + Grafana<br/><i>Monitoramento da API</i>"]

    admin -- "usa pelo navegador (HTTPS)" --> sistema
    gestor -- "usa pelo navegador (HTTPS)" --> sistema
    colab -- "usa pelo navegador ou celular (HTTPS)" --> sistema
    monitor -- "coleta métricas" --> sistema

    classDef person fill:#102650,color:#fff,stroke:#091a3a
    classDef system fill:#0d56bd,color:#fff,stroke:#173d82
    classDef external fill:#f5efe3,color:#14213d,stroke:#dce2eb
    class admin,gestor,colab person
    class sistema system
    class monitor external
```

Os membros das equipes cadastrados como `Colaborador` (cozinheiros, garçons, bartenders) são registros operacionais e não fazem login. Quem precisa acompanhar as tarefas pelo sistema recebe um usuário com o papel `colaborador` ([ADR 0002](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0002-decisoes-equipes-e-alocacao.md) e [ADR 0013](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0013-perfil-colaborador-e-pagina-inicial-por-permissao.md)).

## Nível 2: Contêineres

Unidades de execução, tecnologias e protocolos. Há duas composições com as mesmas imagens: a de **produção** (`deploy/docker-compose.prod.yml`, na Azure) e a de **desenvolvimento local** (`docker-compose.yml`, na raiz).

### Produção (Azure)

```mermaid
flowchart TB
    browser["👤 Navegador"]
    gha["GitHub Actions<br/><i>CI/CD</i>"]
    ghcr["GitHub Container Registry<br/><i>imagens backend e frontend<br/>linux/arm64, tag = SHA</i>"]

    subgraph vm["VM Azure vm-eventospro-prod · Ubuntu 24.04 ARM · Canada Central · Docker Compose"]
        caddy["<b>caddy</b><br/>Caddy 2.10<br/><i>HTTPS Let's Encrypt, HSTS,<br/>roteamento por caminho</i>"]
        web["<b>frontend</b><br/>Nginx + build do React<br/><i>SPA</i>"]
        api["<b>backend</b><br/>Node.js 24 + Express 5<br/><i>API REST /api/v1,<br/>migrations no start</i>"]
        db[("<b>mysql</b><br/>MySQL 8.4<br/><i>volume persistente,<br/>backup diário</i>")]
        prom["<b>prometheus</b><br/><i>coleta /api/v1/metrics</i>"]
        graf["<b>grafana</b><br/><i>servido em /grafana</i>"]
    end

    browser -- "HTTPS 443" --> caddy
    caddy -- "/" --> web
    caddy -- "/api/*" --> api
    caddy -- "/grafana" --> graf
    api -- "Prisma, TCP 3306" --> db
    prom -- "rede interna" --> api
    graf --> prom
    gha -- "push das imagens" --> ghcr
    gha -- "az vm run-command (OIDC)" --> vm
    ghcr -. "docker compose pull" .-> vm

    classDef box fill:#0d56bd,color:#fff,stroke:#173d82
    classDef store fill:#fff5df,color:#14213d,stroke:#e5a72d
    classDef obs fill:#f0eafe,color:#14213d,stroke:#7049b8
    classDef external fill:#f5efe3,color:#14213d,stroke:#dce2eb
    class caddy,web,api box
    class db store
    class prom,graf obs
    class gha,ghcr,browser external
```

| Contêiner | Responsabilidade | Exposição |
|---|---|---|
| `caddy` | Terminação TLS, cabeçalhos de segurança, roteamento de `/`, `/api/*` e `/grafana`, bloqueio de `/api/v1/metrics` | Portas 80 e 443 (únicas abertas no NSG) |
| `frontend` | Servir o build estático do React com fallback de SPA | Somente rede interna |
| `backend` | API REST, autenticação, autorização, regras de negócio, motor de regras, relatórios, métricas | Somente rede interna |
| `mysql` | Persistência relacional | Somente rede interna |
| `prometheus` | Coleta e armazenamento de métricas | Somente rede interna |
| `grafana` | Visualização das métricas, com login próprio | Via Caddy em `/grafana` |

Frontend e API ficam na **mesma origem** (o Caddy roteia por caminho), então o navegador não faz chamadas entre domínios e `VITE_API_URL` fica vazio no build de produção. Cada contêiner tem limite de memória e rotação de logs definidos no Compose.

### Desenvolvimento local

```mermaid
flowchart TB
    browser["👤 Navegador"]

    subgraph compose["Docker Compose"]
        web["<b>frontend</b><br/>Nginx 1.29 + build do React 19<br/><i>SPA: telas, roteamento e<br/>controle de permissões na interface</i>"]
        api["<b>backend</b><br/>Node.js 24 + Express 5 + TypeScript<br/><i>API REST /api/v1, regras de negócio,<br/>motor de regras, JWT/RBAC</i>"]
        db[("<b>mysql</b><br/>MySQL 8<br/><i>volume persistente mysql_data</i>")]
        prom["<b>prometheus</b><br/>Prometheus 3.8<br/><i>coleta /api/v1/metrics a cada 15 s</i>"]
        graf["<b>grafana</b><br/>Grafana 12<br/><i>dashboard EventosPro API Overview</i>"]
    end

    browser -- "HTTPS: carrega a SPA" --> web
    browser -- "JSON/HTTPS + Bearer JWT" --> api
    api -- "Prisma (protocolo MySQL, TCP 3306)" --> db
    prom -- "HTTP scrape" --> api
    graf -- "PromQL" --> prom

    classDef box fill:#0d56bd,color:#fff,stroke:#173d82
    classDef store fill:#fff5df,color:#14213d,stroke:#e5a72d
    classDef obs fill:#f0eafe,color:#14213d,stroke:#7049b8
    class web,api box
    class db store
    class prom,graf obs
```

| Contêiner | Responsabilidade | Porta (padrão) |
|---|---|---|
| `frontend` | Servir o build estático do React e fazer o fallback de rotas da SPA para `index.html` | 8080 |
| `backend` | API REST, autenticação, autorização, regras de negócio, motor de regras, relatórios, métricas | 3000 (somente loopback do host) |
| `mysql` | Persistência relacional | interna |
| `prometheus` | Coleta e armazenamento de métricas | 9090 |
| `grafana` | Visualização das métricas | 3001 |

Localmente o navegador chama a API diretamente pela URL definida em `VITE_API_URL` no build do frontend. Por isso o CORS do backend aceita apenas as origens listadas em `CORS_ORIGIN`, com credenciais habilitadas para que o cookie do refresh token acompanhe as chamadas de autenticação ([ADR 0020](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0020-refresh-token-em-cookie-httponly.md)).

## Nível 3: Componentes da API

Cada módulo de negócio tem as mesmas quatro camadas, e as dependências apontam sempre para dentro (apresentação → aplicação → domínio; infraestrutura implementa as interfaces do domínio).

```mermaid
flowchart TB
    req["Requisição HTTP"]

    subgraph pipeline["Pipeline Express (app.ts)"]
        mw["pino-http (x-request-id) → Helmet → CORS →<br/>métricas → rate limit → JSON parser →<br/>cookie-parser"]
    end

    subgraph modulo["Módulo de negócio (ex.: events)"]
        routes["<b>presentation/routes</b><br/>rotas + authenticate + authorize(permissão)"]
        ctrl["<b>presentation/controllers</b><br/>validação Zod (DTO de entrada),<br/>mapeamento de status HTTP"]
        svc["<b>application</b><br/>Services: casos de uso e regras de negócio"]
        dom["<b>domain</b><br/>tipos, interfaces de repositório (portas),<br/>erros de domínio, funções puras"]
        repo["<b>infrastructure/repositories</b><br/>Prisma*Repository (adaptadores)"]
        fac["<b>infrastructure/factories</b><br/>composição das dependências (DI manual)"]
    end

    audit["AuditService<br/>(módulo auth)"]
    err["errorHandler<br/>(tratamento centralizado)"]
    db[("MySQL")]

    req --> mw --> routes --> ctrl --> svc
    svc --> dom
    repo -. "implementa" .-> dom
    svc --> audit
    repo --> db
    fac -. "instancia e injeta" .-> ctrl & svc & repo
    ctrl -- "erros" --> err
```

### Módulos

| Módulo | Responsabilidade | Principais componentes |
|---|---|---|
| `auth` | Login, refresh e logout (cookie httpOnly), redefinição administrativa e troca obrigatória de senha, usuários (com as travas da conta protegida e da própria conta), papéis, permissões, auditoria e histórico do evento | `AuthService`, `UserService`, `UserPasswordService`, `RoleService`, `AuditService`, `AuditHistoryService`, middlewares `authenticate` e `authorize` |
| `clients` | Clientes PF/PJ e validação de CPF/CNPJ | `ClientService`, `document.ts` |
| `events` | Eventos, ciclo de vida, restauração, replicação e catálogo de serviços | `EventManagementService`, `EventReplicationService`, `ServiceCatalogService`, `replicationSchedule.ts` (deslocamento de prazos, função pura) |
| `teams` | Equipes, membros, colaboradores e alocação em eventos | `TeamService`, `CollaboratorService`, `EventTeamService` |
| `rules` | Cadastro de regras e avaliação (Parte 1 do motor) | `RuleEngineService`, `ruleMatcher` (função pura) |
| `tasks` | Tarefas, matriz de status, comentários e execução do motor (Parte 2) | `TaskService`, `task.statusTransitions.ts` (função pura), `TaskCommentService`, `RuleEngineExecutionService`, `RuleApplicationQueryService` |
| `dashboard` | Indicadores agregados do painel do gestor, inclusive tarefas atrasadas | `DashboardService` |
| `reports` | Relatórios e exportação CSV/PDF | `ReportService`, `report.metrics.ts`, `CsvReportExporter`, `PdfReportExporter` |
| `shared` | Configuração, logger, Prisma, transações, métricas, tratamento de erros, seed | `env.ts`, `trustProxy.ts`, `logger.ts`, `PrismaTransactionRunner`, `metrics.ts`, `errorHandler.ts` (tabela erro de domínio → status HTTP), `seed/DatabaseSeeder.ts` |

### Padrões aplicados

| Padrão | Onde | Por quê |
|---|---|---|
| Clean Architecture / camadas | Todos os módulos | Regras de negócio independentes de Express e Prisma, testáveis com fakes |
| Repository Pattern | `domain/*.types.ts` (interfaces) e `infrastructure/repositories` (Prisma) | Trocar a persistência sem tocar nos serviços; testes unitários sem banco |
| Service Layer | `application/*Service.ts` | Um lugar único para cada caso de uso e suas validações de domínio |
| DTO Pattern | Schemas Zod nos controllers e tipos de entrada/saída no domínio | Contrato explícito da API; dados internos (ex.: `changes` da auditoria, documento do cliente no evento) não vazam |
| Dependency Injection | Construtores + `factories` | Desacoplamento sem container de DI; dependências visíveis na assinatura |
| Middleware Pattern | `authenticate`, `authorize`, rate limit, métricas, `errorHandler` | Preocupações transversais fora dos controllers |
| Unit of Work (transação) | `TransactionRunner` / `PrismaTransactionRunner` | Cada aplicação de regra grava tarefas, alocações e marcador de idempotência atomicamente |
| Strategy | `ReportExporter` (CSV e PDF) | Novos formatos de exportação sem alterar o `ReportService` |
| Ports and Adapters | `eventReplication.types.ts` (portas) e `infrastructure/adapters/replicationGateways.ts` | A replicação usa Tasks e Teams sem depender dos módulos concretos |

O módulo `dashboard` é a exceção consciente ao Repository Pattern: o `DashboardService` executa contagens agregadas diretamente pelo cliente Prisma, por ser somente leitura e não conter regra de negócio além da agregação.

### Exemplo: confirmação de um evento

```mermaid
sequenceDiagram
    actor G as Gestor
    participant FE as Frontend
    participant C as EventController
    participant S as EventManagementService
    participant R as EventRepository
    participant A as AuditService
    participant M as RuleEngineExecutionService

    G->>FE: altera status para Confirmado
    FE->>C: PUT /api/v1/events/:id { status: "CONFIRMADO" }
    C->>C: authorize("events:update") + validação Zod
    C->>S: update(id, dto, actorId)
    S->>R: findById(id)
    S->>S: valida transição PLANEJAMENTO → CONFIRMADO
    S->>R: update(id, dto)
    S->>A: record(EVENT_STATUS_CHANGED)
    S->>M: applyRules(id, actorId)
    M-->>S: { tasksCreated, teamsAutoAssigned, ... }
    S-->>C: evento atualizado
    C-->>FE: 200 OK
    FE-->>G: Central do evento com tarefas e equipes
```

## Frontend

```
apps/frontend/src
├── api/          # um módulo por recurso + httpClient (Axios com renovação automática do token) e tokenStore
├── components/   # componentes reutilizáveis: layout, tabelas, badges, diálogos e formulários de domínio
│   ├── form/     # FormModal e campos reutilizáveis (Field, TextField, MaskedField, Switch...) (ADR 0016)
│   ├── tasks/    # quadro de tarefas: coluna, card, detalhe com comentários e menu de filtros (ADR 0017)
│   └── reports/  # painéis e exportação dos relatórios
├── contexts/     # AuthContext (usuário logado e hasPermission()) e ToastContext (avisos de sucesso e erro)
├── hooks/        # usePolling, useInitialLoad, useFormValidation, useModalDialog, usePageTitle, useSidebarCollapsed, useReport, useOptions
├── pages/        # uma página por rota
├── routes/       # AppRoutes e ProtectedRoute (checagem de permissão por rota)
├── types/        # tipos compartilhados com o contrato da API
├── utils/        # formatação, rótulos, máscaras, regras do quadro e dos prazos, período de relatório, download
└── validation/   # schemas Zod dos formulários, espelhando os do backend
```

- **Autenticação:** o access token fica apenas em memória (`tokenStore`), sem `localStorage`, e o refresh token em cookie httpOnly gravado pelo backend, fora do alcance do JavaScript ([ADR 0020](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0020-refresh-token-em-cookie-httponly.md)). Ao abrir ou recarregar a página, o `AuthProvider` renova a sessão pelo cookie e o `AppRoutes` mostra "Carregando sessão..." até a resposta. O interceptor do Axios renova a sessão quando recebe 401 e repete a requisição original; `refreshSession` garante um único refresh em andamento, porque o backend gira o token a cada renovação.
- **Autorização na interface:** `ProtectedRoute` e `hasPermission` escondem menus, botões e rotas sem a permissão. Ao acessar uma rota não permitida, o usuário vai para a primeira tela do menu que o papel pode abrir (`getHomePath`); sem nenhuma, vê a página "Sem acesso". Com troca de senha pendente, toda rota leva a `/change-password`. A autorização real continua no backend.
- **Erros de renderização:** `RouteErrorBoundary` contém falhas de uma página sem derrubar o layout e o menu.
- **Primeira carga das telas:** `useInitialLoad` e `LoadBoundary` só mostram os dados quando a resposta chega, com indicador de carregamento depois de 300 ms e botão *Tentar de novo* em caso de erro, para a tela nunca exibir zeros antes da resposta ([ADR 0019](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0019-estado-de-carregamento-das-telas.md)).
- **Atualização automática:** `usePolling` atualiza quadro de tarefas, dashboard e Central do evento a cada 30 s, depois da primeira carga ([ADR 0004](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0004-polling-para-atualizacao-automatica.md)).
- **Formulários:** todos abrem no `FormModal`, com validação Zod espelhando a da API, máscaras e erro junto do campo ([ADR 0016](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0016-padrao-de-formularios-em-modal.md)).
- **Quadro de tarefas:** arrastar e soltar com `@dnd-kit/core` e atualização otimista; a matriz de transições do frontend só espelha a do backend ([ADR 0017](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0017-quadro-de-tarefas-arraste-e-comentarios.md)).

## Estrutura do repositório

```
buffet-management-system/
├── apps/
│   ├── backend/      # API (Express + Prisma), Dockerfile, migrations e seed
│   ├── frontend/     # SPA (React + Vite), Dockerfile e nginx.conf
│   └── e2e/          # jornada completa com Playwright
├── deploy/           # Compose de produção, Caddyfile e scripts de provisionamento, deploy e backup
├── docs/adr/         # Architecture Decision Records
├── observability/    # configuração do Prometheus e provisionamento do Grafana
├── .github/workflows # pipeline de CI/CD
├── .github/rulesets  # ruleset de proteção da main
├── docker-compose.yml       # stack local completo
├── docker-compose.dev.yml   # publica só o MySQL para o modo de desenvolvimento
└── sonar-project.properties
```
