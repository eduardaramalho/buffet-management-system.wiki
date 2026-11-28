# API

API REST em JSON, versionada pelo prefixo **`/api/v1`**. Esta página lista todos os endpoints e as convenções gerais. Exemplos de payload e regras detalhadas por recurso estão no [README do backend](https://github.com/eduardaramalho/buffet-management-system/blob/main/apps/backend/README.md).

## Convenções

| Item | Convenção |
|---|---|
| Base URL de produção | `https://eventospro.canadacentral.cloudapp.azure.com/api/v1` |
| Base URL local | `http://localhost:3000/api/v1` |
| Formato | `Content-Type: application/json`, exceto exportações de relatório (`text/csv` e `application/pdf`) |
| Identificadores | UUID v4 |
| Datas | ISO 8601 em UTC (`2026-11-08T18:00:00.000Z`); a interface converte para o fuso do usuário |
| Exclusão | Lógica (soft delete): registros excluídos deixam de aparecer nas listagens |
| Atualização | `PUT` parcial: campo omitido não muda, `null` limpa o campo (quando permitido) |
| Rastreamento | Toda resposta traz o cabeçalho `x-request-id`, que também aparece nos logs |

## Autenticação

1. `POST /api/v1/auth/login` com `{ "email", "password" }` retorna `{ accessToken, user }` (JWT, 15 min) e grava o refresh token (opaco, 7 dias) no cookie `eventospro_rt` (`HttpOnly`, `SameSite=Strict`, `Path=/api/v1/auth`, `Secure` em produção). O refresh token não aparece no corpo ([ADR 0020](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0020-refresh-token-em-cookie-httponly.md)).
2. Envie `Authorization: Bearer <accessToken>` nas demais rotas.
3. Quando o access token expirar (401), ou ao recarregar a página, chame `POST /api/v1/auth/refresh-token` sem corpo: o navegador envia o cookie. O refresh token usado é revogado, um novo é gravado no cookie e a resposta traz o novo `accessToken` (rotação). Sem cookie válido, a resposta é 400 e o cookie é apagado.
4. `POST /api/v1/auth/logout` sem corpo revoga o refresh token do cookie e apaga o cookie (204).

Fora do navegador, guarde o cookie entre as chamadas (ex.: `curl -c cookies.txt` no login e `curl -b cookies.txt -c cookies.txt` no refresh). Em outra origem, o cliente precisa enviar credenciais (`withCredentials` no Axios) e estar em `CORS_ORIGIN`.

A autorização é feita por **permissão** (`recurso:ação`). Cada rota declara a permissão exigida, verificada pelo middleware `authorize`.

## Erros

Todas as respostas de erro têm o formato `{ "message": "..." }`. Erros de validação trazem também `issues` (detalhes do Zod).

| Status | Significado |
|---|---|
| `400` | Violação de regra de negócio (por exemplo, transição de status inválida de evento ou de tarefa), credenciais inválidas, refresh sem cookie válido ou senha temporária vencida (código `TEMP_PASSWORD_EXPIRED`) |
| `401` | Token ausente, inválido ou expirado |
| `403` | Permissão insuficiente, origem não permitida pelo CORS, operação sobre usuário ou papel protegido, papel protegido atribuído na criação de usuário, desativar, excluir ou redefinir a senha da própria conta, ou troca de senha pendente (código `PASSWORD_CHANGE_REQUIRED`) |
| `404` | Recurso não encontrado ou excluído |
| `409` | Conflito: agenda de equipe sobreposta, equipe indisponível na replicação (com a lista `conflicts`), documento de cliente duplicado, cliente com eventos em aberto, nome de serviço duplicado |
| `422` | Payload ou parâmetros fora do formato (Zod) |
| `429` | Limite de requisições excedido |
| `500` | Erro inesperado (registrado em log com o `requestId`) |

## Endpoints

### Infraestrutura

| Método | Rota | Permissão | Descrição |
|---|---|---|---|
| `GET` | `/health` | pública | Health check (`{ "status": "ok" }`) |
| `GET` | `/metrics` | somente rede interna (bloqueada na borda em produção) | Métricas no formato Prometheus |

### Autenticação

| Método | Rota | Permissão | Descrição |
|---|---|---|---|
| `POST` | `/auth/login` | pública (5 tentativas / 15 min) | Login |
| `POST` | `/auth/refresh-token` | cookie do refresh token | Renova a sessão e gira o cookie |
| `POST` | `/auth/logout` | cookie do refresh token | Revoga o refresh token e apaga o cookie |
| `POST` | `/auth/change-password` | autenticado, sem permissão específica (5 / hora) | Troca a própria senha (`currentPassword`, `newPassword`) e devolve um novo access token, com o refresh token novo no cookie |
| `GET` | `/auth/me` | autenticado, sem permissão específica (aceito com troca de senha pendente) | Usuário logado, papéis, permissões e `mustChangePassword` |

### Usuários e papéis

| Método | Rota | Permissão |
|---|---|---|
| `GET` | `/users?search=&role=&status=active\|inactive` | `users:list` |
| `GET` | `/users/:id` | `users:read` |
| `POST` | `/users` | `users:create` |
| `PUT` | `/users/:id` (somente `name` e `email`; outros campos respondem 422) | `users:update` |
| `DELETE` | `/users/:id` | `users:delete` |
| `PATCH` | `/users/:id/activate` | `users:update` |
| `PATCH` | `/users/:id/deactivate` | `users:update` |
| `POST` | `/users/:id/reset-password` (devolve `temporaryPassword` e `expiresAt`) | `users:reset-password` |
| `GET` | `/roles` | `roles:list` |
| `GET` | `/roles/permissions` | `roles:manage-permissions` |
| `GET` | `/roles/:id` | `roles:read` |
| `POST` | `/roles` | `roles:create` |
| `PUT` | `/roles/:id` | `roles:update` |
| `DELETE` | `/roles/:id` | `roles:delete` |
| `POST` | `/roles/:id/permissions` | `roles:manage-permissions` |
| `DELETE` | `/roles/:id/permissions` | `roles:manage-permissions` |

### Clientes

| Método | Rota | Permissão |
|---|---|---|
| `GET` | `/clients?search=` | `clients:list` |
| `GET` | `/clients/:id` | `clients:read` |
| `POST` | `/clients` | `clients:create` |
| `PUT` | `/clients/:id` | `clients:update` |
| `DELETE` | `/clients/:id` | `clients:delete` |

### Eventos e serviços

| Método | Rota | Permissão |
|---|---|---|
| `GET` | `/events?search=&status=&from=&to=` | `events:list` |
| `GET` | `/events/deleted` | `events:restore` |
| `GET` | `/events/:id` (inclui `sourceEvent` e `replicas`) | `events:read` |
| `POST` | `/events` | `events:create` |
| `PUT` | `/events/:id` (inclui mudança de status) | `events:update` |
| `DELETE` | `/events/:id` | `events:delete` |
| `PATCH` | `/events/:id/restore` | `events:restore` |
| `POST` | `/events/:id/services` | `events:update` |
| `DELETE` | `/events/:id/services/:serviceId` | `events:update` |
| `GET` | `/events/:eventId/history` | `audit:read` |
| `GET` | `/events/:id/replication-preview?eventDate=&endDate=` | `events:replicate` |
| `POST` | `/events/:id/replicate` | `events:replicate` |
| `GET` | `/services` | `services:list` |
| `GET` | `/services/:id` | `services:read` |
| `POST` | `/services` | `services:create` |
| `PUT` | `/services/:id` | `services:update` |
| `DELETE` | `/services/:id` | `services:delete` |

### Equipes e colaboradores

| Método | Rota | Permissão |
|---|---|---|
| `GET` | `/teams?search=&specialty=&status=` | `teams:list` |
| `GET` | `/teams/:id` | `teams:read` |
| `POST` | `/teams` | `teams:create` |
| `PUT` | `/teams/:id` | `teams:update` |
| `DELETE` | `/teams/:id` | `teams:delete` |
| `PATCH` | `/teams/:id/activate` | `teams:update` |
| `PATCH` | `/teams/:id/deactivate` | `teams:update` |
| `POST` | `/teams/:id/members` | `teams:manage-members` |
| `DELETE` | `/teams/:id/members/:collaboratorId` | `teams:manage-members` |
| `GET` | `/teams/events/:eventId` | `teams:assign-event` |
| `GET` | `/teams/:teamId/events` | `teams:assign-event` |
| `POST` | `/teams/:teamId/events/:eventId` | `teams:assign-event` |
| `DELETE` | `/teams/:teamId/events/:eventId` | `teams:assign-event` |
| `GET` | `/collaborators?search=` | `collaborators:manage` |
| `GET` | `/collaborators/:id` | `collaborators:manage` |
| `POST` | `/collaborators` | `collaborators:manage` |
| `PUT` | `/collaborators/:id` | `collaborators:manage` |
| `PATCH` | `/collaborators/:id/status` | `collaborators:manage` |

### Motor de regras

| Método | Rota | Permissão | Descrição |
|---|---|---|---|
| `GET` | `/rules?search=&isActive=` | `rules:list` | Lista regras |
| `GET` | `/rules/:id` | `rules:read` | Detalha regra com requisitos e modelos |
| `POST` | `/rules` | `rules:create` | Cria regra (até 20 modelos de tarefa, cada um com especialidade responsável opcional) |
| `PUT` | `/rules/:id` | `rules:update` | Atualiza regra |
| `DELETE` | `/rules/:id` | `rules:delete` | Exclui logicamente |
| `PATCH` | `/rules/:id/activate` | `rules:update` | Ativa |
| `PATCH` | `/rules/:id/deactivate` | `rules:update` | Desativa |
| `GET` | `/events/:eventId/rule-matches` | `rules:evaluate` | Parte 1: regras que casam com o evento |
| `POST` | `/events/:eventId/apply-rules` | `rules:apply` | Parte 2: gera tarefas e aloca equipes (aceita `forceRuleId`) |
| `GET` | `/events/:eventId/rule-applications` | `rules:read` | Regras já aplicadas ao evento |

### Tarefas

| Método | Rota | Permissão |
|---|---|---|
| `GET` | `/tasks?eventId=&status=` | `tasks:list` |
| `GET` | `/tasks/:id` | `tasks:read` |
| `POST` | `/tasks` | `tasks:create` |
| `PUT` | `/tasks/:id` | `tasks:update` |
| `DELETE` | `/tasks/:id` | `tasks:delete` |
| `PATCH` | `/tasks/:id/status` (só transições válidas, [ADR 0014](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0014-ciclo-de-vida-das-tarefas.md)) | `tasks:update-status` |
| `GET` | `/tasks/:id/comments` | `tasks:read` |
| `POST` | `/tasks/:id/comments` (`{ "body" }`, de 1 a 2.000 caracteres) | `tasks:comment` |

### Dashboard

| Método | Rota | Permissão |
|---|---|---|
| `GET` | `/dashboard/summary` | `dashboard:view` |
| `GET` | `/dashboard/upcoming-events` | `dashboard:view` |
| `GET` | `/dashboard/tasks-by-status` | `dashboard:view` |

### Relatórios

Todos exigem `from` e `to` (período máximo de 366 dias). Listagens aceitam `page` e `pageSize` (até 100). Exportações aceitam `format=csv|pdf`.

| Método | Rota | Permissão | Filtros opcionais |
|---|---|---|---|
| `GET` | `/reports/events` | `reports:view` | `status`, `serviceType`, `clientId` |
| `GET` | `/reports/events/export` | `reports:view` | idem |
| `GET` | `/reports/tasks` | `reports:view` | `status`, `teamId`, `origin` (`REGRA` ou `MANUAL`) |
| `GET` | `/reports/tasks/export` | `reports:view` | idem |
| `GET` | `/reports/teams-performance` | `reports:view` | nenhum |
| `GET` | `/reports/teams-performance/export` | `reports:view` | nenhum |

### Regras de destaque por recurso

- **Serviços:** nome único entre ativos (409); o serviço "Outro" não pode ser excluído e o tipo de um serviço não muda (400); serviço inexistente ou excluído responde 404.
- **Replicação:** `replication-preview` é somente leitura e devolve o rascunho com prazos recalculados, disponibilidade das equipes e avisos; `replicate` grava tudo em uma transação. Na tarefa copiada, `dueDate` omitido recalcula o prazo e `null` deixa sem prazo.
- **Restauração:** `PATCH /events/:id/restore` devolve o evento como estava; responde 400 se o evento não estiver excluído.
- **Usuários:** usuário inexistente responde 404 em todas as rotas de `/users/:id`. A conta com papel protegido não é editada, desativada, excluída nem tem a senha redefinida (403), e o papel protegido não é aceito em `POST /users` (403). A própria conta não pode ser desativada, excluída nem ter a senha redefinida por essas rotas; a própria senha muda por `POST /auth/change-password` ([ADR 0018](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0018-gestor-com-acesso-completo-e-admin-protegido.md)).
- **Tarefas:** Pendente → Em andamento → Concluída, Em andamento pode voltar para Pendente e Concluída e Cancelada são terminais. Mudar para o mesmo status responde 400. Em evento encerrado, as tarefas abertas só podem ser canceladas. Comentários são aceitos em qualquer status e geram auditoria `TASK_COMMENTED`.
- **Histórico do evento:** `GET /events/:eventId/history` devolve as 20 entradas mais recentes com uma mensagem de negócio em português (`message`), o autor e a data, sem o código interno da ação nem o campo `changes`.

## Exemplo rápido

```bash
# login
curl -s -X POST http://localhost:3000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@buffet.local","password":"<senha>"}'

# listar eventos confirmados
curl -s "http://localhost:3000/api/v1/events?status=CONFIRMADO" \
  -H "Authorization: Bearer <accessToken>"

# reaplicar regras de um evento
curl -s -X POST http://localhost:3000/api/v1/events/<eventId>/apply-rules \
  -H "Authorization: Bearer <accessToken>" \
  -H "Content-Type: application/json" -d '{}'
```
