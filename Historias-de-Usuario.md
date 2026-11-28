# Histórias de Usuário

As histórias estão escritas do ponto de vista dos perfis descritos em [Requisitos](Requisitos). O "gestor" aqui é quem organiza a operação do buffet, independentemente do papel técnico que recebe no sistema.

Legenda: ✅ implementada · 🟡 parcial · ⏳ planejada

## Acesso

| ID | História | Critérios de aceite | Situação |
|---|---|---|---|
| US01 | Como usuário, quero entrar no sistema com e-mail e senha para acessar as funcionalidades do meu perfil. | Credenciais válidas levam à primeira tela que o papel do usuário pode abrir. Credenciais inválidas retornam a mensagem genérica "Credenciais inválidas", sem revelar se o e-mail existe. Após 5 tentativas em 15 min o login é bloqueado temporariamente. | ✅ |
| US02 | Como usuário, quero continuar logado enquanto uso o sistema, sem digitar a senha a cada 15 minutos. | Quando o token de acesso expira, o frontend renova a sessão automaticamente com o refresh token e repete a requisição. Recarregar a página mantém o login na mesma tela, pelo cookie httpOnly. Ao sair, o refresh token é revogado e o F5 não restaura a sessão. | ✅ |
| US03 | Como usuário que esqueceu a senha, quero recuperar o acesso com a ajuda de quem administra o sistema. | A tela de login orienta a procurar o administrador. O administrador ou o gestor clica em "Redefinir senha" e vê uma senha temporária uma única vez, válida por 24 horas. No próximo login o usuário é obrigado a definir uma nova senha (mínimo 8 caracteres, diferente da temporária) antes de usar o sistema, e as sessões antigas são encerradas. | ✅ |
| US04 | Como administrador ou gestor, quero cadastrar usuários e definir seus papéis para controlar quem acessa o quê. | Usuários podem ser criados, editados, ativados, inativados e excluídos logicamente. A conta do administrador aparece na lista, mas não pode ser editada, inativada nem ter a senha redefinida, e o papel `admin` não aparece no cadastro. Ninguém desativa nem exclui a própria conta. A edição não altera a senha. | ✅ |
| US05 | Como administrador, quero criar papéis e escolher suas permissões para adaptar o sistema à minha equipe. | Só o administrador cria, edita e exclui papéis e muda as permissões deles. Papéis personalizados podem receber e perder permissões. O papel `admin` é protegido. Menus e rotas respeitam as permissões do usuário. | ✅ |
| US26 | Como colaborador, quero ver os eventos e as tarefas e marcar o andamento do que executo. | Abre em Eventos, consulta a Central do evento e o quadro de tarefas, muda o status das tarefas e comenta nelas. Não vê botões de criar, editar ou excluir, e o backend recusa essas ações. | ✅ |
| US28 | Como gestor, quero operar o sistema inteiro sem depender do administrador. | O gestor abre no Dashboard e acessa eventos, clientes, serviços, equipes, colaboradores, regras, tarefas, relatórios, auditoria e usuários. Só a gestão de papéis e permissões fica com o administrador. | ✅ |

## Cadastros

| ID | História | Critérios de aceite | Situação |
|---|---|---|---|
| US06 | Como gestor, quero cadastrar meus clientes para vinculá-los aos eventos. | Cliente PF ou PJ com nome obrigatório. CPF/CNPJ opcional, validado e único. Busca por nome, e-mail ou documento. Exclusão bloqueada se houver eventos em aberto. | ✅ |
| US07 | Como gestor, quero cadastrar um evento com os serviços contratados para iniciar o planejamento. | O evento exige cliente ativo, nome, data, local, tipo e número de convidados. Serviços são escolhidos do catálogo; "Outro" exige um rótulo. O evento nasce em Planejamento. | ✅ |
| US24 | Como gestor, quero manter o catálogo de serviços que o buffet oferece para usá-los nos eventos. | Serviços com nome único (sem diferenciar maiúsculas e acentos). O serviço "Outro" já vem cadastrado, pode ser renomeado, mas não excluído. Excluir um serviço não o remove dos eventos que já o contrataram. | ✅ |
| US25 | Como gestor, quero recuperar um evento excluído por engano. | A lista de eventos tem a visão "Excluídos". Restaurar devolve o evento como estava (status, serviços, equipes e tarefas) e registra no histórico. | ✅ |
| US08 | Como gestor, quero mudar o status do evento conforme ele avança para refletir a situação real. | Só transições válidas são aceitas. Cancelar um evento confirmado ou em andamento, ou mudar data/local de um evento confirmado, pede motivo. Toda mudança aparece no histórico. | ✅ |
| US09 | Como gestor, quero cadastrar colaboradores e montar equipes por especialidade para reutilizá-las em vários eventos. | Equipe tem nome, especialidade e membros, com no máximo um líder. Equipes podem ser inativadas sem perder o histórico. | ✅ |
| US10 | Como gestor, quero alocar equipes a um evento sem correr o risco de colocá-las em dois lugares ao mesmo tempo. | Alocação em horário sobreposto é recusada com aviso de conflito. Equipes inativas e eventos encerrados não aceitam alocação. | ✅ |

## Motor de regras

| ID | História | Critérios de aceite | Situação |
|---|---|---|---|
| US11 | Como gestor, quero transformar o conhecimento da operação em regras para que nenhuma tarefa dependa da memória de alguém. | Uma regra combina condições (tipos de evento, faixa de convidados, serviços exigidos), equipes exigidas por especialidade e até 20 modelos de tarefa com prazo relativo. Regras podem ser ativadas e desativadas. | ✅ |
| US12 | Como gestor, quero ver quais regras se aplicam a um evento antes de confirmá-lo para conferir o planejamento. | Na Central do evento em Planejamento, o painel do motor lista as regras que casam com o evento e os requisitos de equipe. | ✅ |
| US13 | Como gestor, quero que ao confirmar o evento as tarefas sejam geradas e as equipes alocadas automaticamente. | Ao confirmar, cada regra que casa gera suas tarefas (prazo = data do evento menos N dias) aloca equipes ativas e livres da especialidade exigida e atribui cada tarefa à equipe da especialidade indicada no modelo (a que tiver menos tarefas em aberto no evento). O resultado aparece no quadro de tarefas e na Central do evento. | ✅ |
| US14 | Como gestor, quero ser avisado quando faltar equipe para um evento. | Sem equipe disponível, é criada uma tarefa de alerta "Faltam N equipe(s) de ESPECIALIDADE para o evento", sem equipe atribuída. O menu Tarefas exibe a contagem de tarefas sem equipe. | ✅ |
| US15 | Como gestor, quero reaplicar as regras quando cadastrar uma regra nova, sem duplicar o que já foi gerado. | O botão "Reaplicar" processa apenas regras ainda não aplicadas ao evento. Tarefas canceladas ou excluídas não são recriadas. | ✅ |

## Operação

| ID | História | Critérios de aceite | Situação |
|---|---|---|---|
| US16 | Como gestor, quero criar, editar e excluir tarefas manualmente para cobrir particularidades que as regras não preveem. | Tarefa manual nasce Pendente, com evento e título obrigatórios. A equipe atribuída precisa estar alocada ao evento. Tarefas encerradas não podem ser alteradas. | ✅ |
| US17 | Como membro da operação, quero atualizar o status das tarefas para que todos saibam o que já foi feito. | O quadro tem uma coluna por status e o card é arrastado para a coluna nova, com alternativa por botões no detalhe. A tarefa precisa passar por Em andamento antes de Concluída, e Em andamento pode voltar para Pendente. Movimento inválido é recusado com o motivo e o card volta. Cancelar pede confirmação. Concluir registra a data de conclusão. Tarefas encerradas não reabrem. | ✅ |
| US27 | Como membro da operação, quero registrar observações em uma tarefa para que a equipe saiba o que aconteceu. | No detalhe da tarefa, o usuário lê os comentários anteriores, com autor e data, e registra um novo (até 2.000 caracteres). Tarefas concluídas e canceladas também aceitam comentários. | ✅ |
| US29 | Como gestor, quero ver quais tarefas estão atrasadas para agir antes do evento. | Tarefas Pendentes ou Em andamento com prazo vencido aparecem destacadas no quadro e na Central do evento, e o dashboard mostra a contagem de tarefas atrasadas. As tarefas são listadas por prazo, com as sem prazo no fim. | ✅ |
| US18 | Como gestor, quero acompanhar as tarefas sem recarregar a página para reagir rápido a atrasos. | O quadro, o dashboard e a Central do evento se atualizam sozinhos a cada 30 s, mostram "Atualizado há X s" e têm o botão "Atualizar agora". | ✅ |
| US19 | Como gestor, quero ver tudo sobre um evento em uma única tela. | A Central do evento mostra cliente, dados do evento, serviços, equipes, tarefas com progresso, regras aplicadas e as 20 últimas entradas do histórico. | ✅ |

## Gestão

| ID | História | Critérios de aceite | Situação |
|---|---|---|---|
| US20 | Como gestor, quero um dashboard com a visão geral da operação para decidir onde agir. | Mostra eventos do mês, tarefas pendentes, tarefas atrasadas, equipes ativas, conclusão no prazo, próximos eventos e tarefas por status. | ✅ |
| US21 | Como gestor, quero relatórios por período para avaliar eventos, tarefas e equipes. | Três relatórios com filtros, paginação, gráficos de barras e indicadores de tarefas esquecidas, pontualidade e tempo médio de atribuição. | ✅ |
| US22 | Como gestor, quero exportar os relatórios em CSV e PDF para compartilhar ou arquivar. | CSV abre corretamente no Excel em português. PDF em A4 paisagem com cabeçalho, resumo e paginação. Cada exportação é auditada. | ✅ |
| US23 | Como gestor, quero criar um evento a partir de outro já realizado para não repetir a configuração. | Na Central do evento, "Replicar evento" abre um painel lateral em dois passos: dados do novo evento (nome e data obrigatórios, demais campos pré-preenchidos e editáveis) e revisão das tarefas manuais (prazo recalculado, editáveis) e equipes (com disponibilidade na nova data). Equipe indisponível impede a criação e é explicada. A réplica mostra "Replicado de X" e a origem lista os eventos criados a partir dela. | ✅ |

## Rastreabilidade

| História | Requisitos | Backend | Frontend |
|---|---|---|---|
| US01, US02 | RF01 | `modules/auth` (`AuthService`, `JwtTokenProvider`, cookie do refresh token) | `pages/LoginPage.tsx`, `api/httpClient.ts`, `api/tokenStore.ts`, `contexts/AuthContext.tsx` |
| US03 | RF02 | `modules/auth` (`UserPasswordService`, `AuthService.changePassword`, `authenticate`) | `components/ResetPasswordDialog.tsx`, `pages/ChangePasswordPage.tsx`, `pages/LoginPage.tsx` |
| US26, US28 | RF18 | Matriz de permissões em `shared/seed/seedData.ts`, `UserService` (travas da conta protegida e da própria conta) | `utils/homePath.ts`, `pages/TasksBoardPage.tsx`, `pages/EventsListPage.tsx`, `pages/UsersListPage.tsx` |
| US04 | RF03 | `modules/auth` (`UserService`, `UserController`) | `pages/UsersListPage.tsx`, `components/UserForm.tsx` |
| US05 | RF04 | `modules/auth` (`RoleService`, `authorize`) | `pages/RolesListPage.tsx`, `components/RoleForm.tsx`, `routes/ProtectedRoute.tsx` |
| US06 | RF05 | `modules/clients` | `pages/ClientsListPage.tsx`, `components/ClientForm.tsx` |
| US07, US08 | RF07, RF08 | `modules/events` (`EventManagementService`) | `pages/EventsListPage.tsx`, `components/EventForm.tsx` |
| US24 | RF06 | `modules/events` (`ServiceCatalogService`) | `pages/ServicesListPage.tsx`, `components/ServiceForm.tsx` |
| US25 | RF26 | `modules/events` (`EventManagementService.restore`) | `pages/EventsListPage.tsx` |
| US09 | RF09, RF10 | `modules/teams` (`TeamService`, `CollaboratorService`) | `pages/TeamsListPage.tsx`, `pages/CollaboratorsListPage.tsx` |
| US10 | RF11 | `modules/teams` (`EventTeamService`) | `pages/TeamsListPage.tsx` |
| US11 | RF12 | `modules/rules` (`RuleController`, `PrismaRuleRepository`) | `pages/RulesListPage.tsx`, `components/RuleForm.tsx` |
| US12 | RF13 | `modules/rules` (`RuleEngineService`, `ruleMatcher`) | `pages/EventDetailsPage.tsx` |
| US13, US14, US15 | RF14, RF15, RF16 | `modules/tasks` (`RuleEngineExecutionService`) | `pages/EventDetailsPage.tsx`, `components/InternalLayout.tsx` |
| US16, US17 | RF17, RF18 | `modules/tasks` (`TaskService`, `task.statusTransitions.ts`) | `pages/TasksBoardPage.tsx`, `components/tasks/*`, `components/TaskForm.tsx`, `utils/taskBoard.ts` |
| US27 | RF27 | `modules/tasks` (`TaskCommentService`, `TaskCommentController`) | `components/tasks/TaskDetailDialog.tsx` |
| US29 | RF19, RF22 | `modules/dashboard` (`DashboardService`, contagem de atrasadas) | `utils/taskSchedule.ts`, `pages/TasksBoardPage.tsx`, `pages/EventDetailsPage.tsx`, `pages/DashboardPage.tsx` |
| US18 | RF19 | (sem alteração no backend) | `hooks/usePolling.ts`, `components/RefreshIndicator.tsx` |
| US19 | RF20, RF21 | `modules/auth` (`AuditHistoryService`), `modules/tasks` (`RuleApplicationQueryService`) | `pages/EventDetailsPage.tsx` |
| US20 | RF22 | `modules/dashboard` | `pages/DashboardPage.tsx` |
| US21, US22 | RF23, RF24 | `modules/reports` | `pages/ReportsPage.tsx`, `components/reports/*` |
| US23 | RF25 | `modules/events` (`EventReplicationService`) | `components/ReplicateEventDialog.tsx`, `pages/EventDetailsPage.tsx` |

Os caminhos do backend são relativos a `apps/backend/src` e os do frontend a `apps/frontend/src`.
