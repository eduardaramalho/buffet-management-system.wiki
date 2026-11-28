# Decisões Técnicas

As decisões com impacto em comportamento, schema ou arquitetura são registradas como **ADRs** (Architecture Decision Records) na pasta [`docs/adr`](https://github.com/eduardaramalho/buffet-management-system/tree/main/docs/adr) do repositório. Cada ADR descreve contexto, decisão, alternativas descartadas e consequências.

## Registro de ADRs

| ADR | Título | Status | Resumo |
|---|---|---|---|
| [0001](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0001-eventos-servicos-e-status.md) | Serviços contratados e ciclo de vida do evento | Aceito | Serviços como catálogo N:N; matriz fechada de transições de status validada no domínio |
| [0002](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0002-decisoes-equipes-e-alocacao.md) | Pessoas de equipe e alocação em eventos | Aceito | Membros são `Collaborator`, não `User`; equipes reutilizáveis, mas sem eventos simultâneos |
| [0003](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0003-task-de-alerta-e-idempotencia-do-motor-de-regras.md) | Task de alerta, idempotência e escopo de status no motor de regras | Aceito | Falta de equipe vira tarefa de alerta; idempotência por `RuleApplication`; reprocessamento só completa ausências |
| [0004](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0004-polling-para-atualizacao-automatica.md) | Atualização automática via polling | Aceito | Polling de 30 s no cliente; SSE e WebSocket descartados por ora |
| [0005](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0005-cadastro-de-clientes.md) | Cadastro de clientes e vínculo com eventos | Aceito | Cliente PF/PJ com validação de documento; migração *expand/contract* do vínculo com eventos |
| [0006](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0006-relatorios-gerenciais.md) | Relatórios gerenciais e exportação | Aceito | Módulo somente leitura, sem N+1, recorte pela data do evento, exportação CSV/PDF no backend (Strategy) |
| [0007](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0007-politica-de-qualidade-e-cobertura.md) | Política de qualidade, cobertura e Quality Gate | Aceito | Exclusões de cobertura idênticas no Jest, Vitest e Sonar; thresholds de 85% (backend) e 80% (frontend) nas quatro métricas; Quality Gate reprova o pipeline |
| [0008](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0008-replicacao-de-eventos.md) | Replicação de eventos (RF25) | Aceito | Copia dados, serviços, tarefas manuais (prazo deslocado) e equipes disponíveis em uma transação; tarefas de regra são regeradas pelo motor; linhagem no banco |
| [0009](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0009-gestao-do-catalogo-de-servicos.md) | Gestão do catálogo de serviços (RF06) | Aceito | Nome único entre ativos, "Outro" criado pelo seed e protegido, tipo imutável, 404 para inexistente |
| [0010](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0010-atribuicao-automatica-de-tarefas.md) | Atribuição automática das tarefas geradas | Aceito | Especialidade opcional no modelo; tarefa vai para a equipe da especialidade com menos tarefas em aberto no evento |
| [0011](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0011-hospedagem-e-deploy.md) | Hospedagem em produção e deploy contínuo | Aceito | VM ARM na Azure com Docker Compose e Caddy; imagens no GHCR; deploy pelo GitHub Actions com OIDC e `run-command`, sem SSH |
| [0012](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0012-recuperacao-de-senha-por-redefinicao-administrativa.md) | Recuperação de senha por redefinição administrativa | Aceito | Fluxo por e-mail removido; administrador gera senha temporária de 24 h; troca obrigatória bloqueada no backend pela claim do token; edição de usuário não muda senha |
| [0013](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0013-perfil-colaborador-e-pagina-inicial-por-permissao.md) | Perfil colaborador e página inicial por permissão | Aceito | Colaborador consulta eventos e tarefas e só muda status; seed como fonte da verdade das permissões; usuário abre na primeira tela permitida |
| [0014](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0014-ciclo-de-vida-das-tarefas.md) | Ciclo de vida das tarefas | Aceito | Matriz de transições no domínio: a tarefa passa por Em andamento antes de Concluída, Em andamento pode voltar para Pendente, terminais sem saída; em evento encerrado só cancelar; mesmo status responde 400 |
| [0015](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0015-interpretacao-de-requisitos-da-rfc.md) | Interpretação de requisitos da RFC | Aceito | "Recursos" são equipes por especialidade; a sequência das tarefas vem do prazo; glossário entre tipo de evento e serviço contratado; tipos e especialidades como enums |
| [0016](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0016-padrao-de-formularios-em-modal.md) | Padrão de formulários em modal centralizado | Aceito | `FormModal` único, campos reutilizáveis, validação Zod espelhando a API, máscaras, erro junto do campo e aviso de sucesso |
| [0017](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0017-quadro-de-tarefas-arraste-e-comentarios.md) | Quadro de tarefas com arraste, detalhe e comentários | Aceito | `@dnd-kit/core` com atualização otimista, alternativa acessível por botões, detalhe em modal e comentários em `task_comments` com a permissão `tasks:comment` |
| [0018](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0018-gestor-com-acesso-completo-e-admin-protegido.md) | Gestor com acesso completo e admin como conta protegida | Aceito | Gestor derivado do admin sem a gestão de papéis e abrindo no Dashboard; papel protegido fora do cadastro; própria conta travada; 404 para usuário inexistente |
| [0019](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0019-estado-de-carregamento-das-telas.md) | Estado de carregamento ao abrir as telas | Aceito | `useInitialLoad` e `LoadBoundary`: a tela não mostra zeros antes da resposta, indicador só depois de 300 ms e *Tentar de novo* no erro |
| [0020](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0020-refresh-token-em-cookie-httponly.md) | Refresh token em cookie httpOnly e sessão mantida ao recarregar | Aceito | Refresh token sai do corpo e vai em cookie `HttpOnly`, `SameSite=Strict`, `Path=/api/v1/auth`; access token segue em memória; o frontend restaura a sessão no carregamento com um único refresh em andamento |
| [0021](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0021-ambientes-desenvolvimento-e-producao-sem-staging.md) | Ambientes de desenvolvimento e produção, sem staging | Aceito | Dois ambientes isolados; estabilidade da produção garantida pelos checks obrigatórios, E2E e imagens imutáveis no GHCR; staging previsto quando houver cliente real ou migrations destrutivas |

## Decisões estruturais

Decisões tomadas na concepção do projeto e aplicadas em todos os módulos.

### Monólito modular em vez de microsserviços

**Decisão:** uma única API organizada em módulos de negócio independentes (`auth`, `clients`, `events`, `teams`, `rules`, `tasks`, `dashboard`, `reports`).

**Por quê:** o domínio é coeso (todo módulo gira em torno do evento), o volume esperado é de uma empresa de pequeno ou médio porte e há uma única desenvolvedora. Microsserviços trariam custo de rede, consistência distribuída e infraestrutura sem benefício proporcional. A divisão em módulos com fronteiras claras mantém a possibilidade de extrair um serviço no futuro.

### Clean Architecture por módulo

**Decisão:** cada módulo tem `domain`, `application`, `infrastructure` e `presentation`, com dependências apontando para o domínio.

**Por quê:** as regras de negócio (transições de status, conflito de agenda, motor de regras, indicadores) ficam isoladas de Express e Prisma, o que permite testá-las com repositórios falsos e trocar detalhes de infraestrutura sem reescrever casos de uso.

**Trade-off:** mais arquivos e interfaces por funcionalidade do que um MVC simples.

### Injeção de dependências manual

**Decisão:** dependências recebidas pelo construtor e montadas em `infrastructure/factories`, sem container de DI.

**Por quê:** o grafo de dependências é pequeno e explícito; um container (InversifyJS, tsyringe) adicionaria decorators, metadados de reflexão e uma curva de aprendizado sem ganho real neste porte. Nos testes, as dependências são substituídas por fakes diretamente no construtor.

### MySQL com Prisma

**Decisão:** MySQL 8 como banco (definido na RFC) e Prisma 7 como ORM e ferramenta de migrations.

**Por quê:** o modelo é fortemente relacional (eventos, equipes, tarefas, regras e histórico). O Prisma oferece tipos gerados a partir do schema, migrations versionadas e consultas parametrizadas por padrão. Para agregações que o Prisma não expressa bem, usa-se SQL parametrizado (`Prisma.sql`), como no relatório de equipes.

### Autenticação com JWT e refresh token opaco

**Decisão:** access token JWT de curta duração e refresh token aleatório guardado como hash e rotacionado a cada uso, entregue ao navegador em cookie httpOnly.

**Por quê:** o JWT evita consulta ao banco para validar a identidade a cada requisição; o refresh token opaco pode ser revogado (logout, rotação) e, por ser guardado como hash, não serve para nada se o banco vazar. Em cookie httpOnly com `SameSite=Strict`, ele mantém a sessão ao recarregar a página sem ficar acessível a um XSS ([ADR 0020](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0020-refresh-token-em-cookie-httponly.md)). A recuperação de senha é feita pelo administrador, com senha temporária e troca obrigatória, sem depender de envio de e-mail.

### RBAC por permissão, nunca por nome de papel

**Decisão:** rotas e serviços verificam permissões (`recurso:ação`). Comparações com o nome do papel (por exemplo, `role === "admin"`) são proibidas; a proteção do administrador usa o atributo `is_protected`.

**Por quê:** papéis podem ser criados e renomeados pela interface sem quebrar a autorização, e cada permissão é testável isoladamente.

### Auditoria explícita nos serviços

**Decisão:** cada serviço chama `AuditService.record()` nos pontos de negócio relevantes, em vez de um middleware genérico de auditoria.

**Por quê:** um middleware só enxerga a requisição HTTP; o serviço conhece o significado da operação (`EVENT_STATUS_CHANGED`, `TEAM_AUTO_ASSIGNED`, `REPORT_EXPORTED`) e pode escolher o que gravar, o que também viabiliza a minimização de dados exigida pela LGPD.

### Validação com Zod e erros padronizados

**Decisão:** schemas Zod nos controllers como DTOs de entrada; erros de formato sempre retornam 422, erros de regra de negócio retornam 400, 404 ou 409, tudo traduzido no `errorHandler` central. No frontend, cada formulário tem um schema Zod com os mesmos limites, só para antecipar o erro ao usuário ([ADR 0016](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0016-padrao-de-formularios-em-modal.md)).

**Por quê:** separa "o payload está malformado" de "a operação viola uma regra", o que facilita o tratamento no frontend e nos testes.

### Testes de backend sem banco real

**Decisão:** testes unitários e de integração HTTP (Supertest) usam repositórios falsos e mocks; o banco real é usado apenas pela suíte E2E, em uma base dedicada que é recriada a cada execução.

**Por quê:** testes rápidos e determinísticos no CI, sem risco de apagar dados de desenvolvimento.

### Frontend sem biblioteca de componentes

**Decisão:** componentes próprios (`Button`, `Table`, `Badge`, `BarChart` etc.) e CSS com tokens, sem Material UI, Tailwind ou bibliotecas de gráficos.

**Por quê:** identidade visual própria, bundle menor e autoria clara da interface, atendendo à orientação do Portfólio de evitar templates prontos sem personalização. A única biblioteca de interação é o `@dnd-kit/core`, usada só para o arrastar e soltar do quadro de tarefas, sem componentes visuais prontos ([ADR 0017](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0017-quadro-de-tarefas-arraste-e-comentarios.md)).

### Logs estruturados com Pino

**Decisão:** Pino com saída JSON em produção e formatação legível apenas em desenvolvimento, com `x-request-id` em cada requisição.

**Por quê:** baixo overhead e logs prontos para ingestão por ferramentas de observabilidade, permitindo correlacionar uma resposta de erro ao log correspondente.

### Infraestrutura própria em vez de plataforma gerenciada

**Decisão:** uma VM Linux na Azure com Docker Compose, em vez de serviços como App Service, Vercel ou Render.

**Por quê:** o Playbook do Portfólio veda ou desaconselha plataformas que escondem a infraestrutura e o deploy. Com a VM, a mesma composição de contêineres usada em desenvolvimento roda em produção, e cada parte (proxy, HTTPS, rede, backup, pipeline) é visível e defensável. O custo é assumir a operação do sistema operacional e do banco ([ADR 0011](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0011-hospedagem-e-deploy.md)).

### Testes E2E em pacote separado

**Decisão:** Playwright em `apps/e2e`, com dependências próprias.

**Por quê:** evita misturar dependências de navegador com as do backend e do frontend e permite rodar a jornada completa contra os dois aplicativos reais.

## Como registrar uma nova decisão

1. Crie `docs/adr/NNNN-titulo-curto.md` com as seções **Status**, **Contexto**, **Decisão**, **Prós**, **Contras**, **Alternativas descartadas** e **Consequências**.
2. Referencie o ADR no código quando a regra não for óbvia (comentário curto apontando o número).
3. Atualize a tabela desta página.
