# Como Rodar

Há duas formas de executar o projeto localmente: **tudo em contêineres** (mais rápido para avaliar) ou **em modo de desenvolvimento** (com recarga automática, para programar).

## Pré-requisitos

| Ferramenta | Versão | Uso |
|---|---|---|
| Git | qualquer recente | Clonar o repositório |
| Docker + Docker Compose | Docker Desktop recente | Opção 1 |
| Node.js | 24.x (a mesma do CI e das imagens) | Opção 2 e testes |
| MySQL | 8.x | Opção 2 (pode ser o próprio contêiner do Compose) |

```bash
git clone https://github.com/eduardaramalho/buffet-management-system.git
cd buffet-management-system
```

## Opção 1: tudo com Docker Compose

1. Crie o `.env` da raiz a partir do exemplo e **troque todos os segredos e senhas**:

   ```bash
   cp .env.example .env
   ```

2. Suba os serviços:

   ```bash
   docker compose up --build -d
   ```

   Na inicialização, o backend aplica as migrations (`prisma migrate deploy`) e só então começa a responder. O frontend aguarda o health check do backend.

3. Crie as permissões, os papéis, o serviço "Outro" e o usuário administrador (seed):

   ```bash
   docker compose exec backend node dist/seed.js
   ```

   O seed é idempotente e pode ser executado de novo a qualquer momento (por exemplo, para criar permissões novas). A senha do administrador vem de `ADMIN_INITIAL_PASSWORD` e só é definida na criação.

4. Acesse:

| Serviço | Endereço |
|---|---|
| Aplicação | http://localhost:8080 |
| API | http://localhost:3000/api/v1 |
| Health check | http://localhost:3000/api/v1/health |
| Métricas | http://localhost:3000/api/v1/metrics |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3001 (usuário e senha definidos em `GRAFANA_ADMIN_USER` e `GRAFANA_ADMIN_PASSWORD`) |

Para parar mantendo os dados: `docker compose down`. Para apagar também os volumes: `docker compose down -v`.

## Opção 2: modo de desenvolvimento

Backend e frontend rodam na máquina, com recarga automática; só o MySQL fica em contêiner. Os comandos funcionam no PowerShell e no Bash.

### 1. Banco de dados

Suba só o MySQL, publicado em `127.0.0.1:3307` pelo `docker-compose.dev.yml`. A porta 3307 evita conflito com um MySQL instalado na máquina, que costuma ocupar a 3306; para trocar, defina `MYSQL_DEV_PORT`. O contêiner usa as credenciais do `.env` da raiz, então crie esse arquivo antes:

```bash
cp .env.example .env
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d mysql
```

Também é possível usar um MySQL 8 instalado na máquina.

### 2. Backend (`apps/backend`)

Copie o `.env` e ajuste `DATABASE_URL` com o usuário e a senha do `.env` da raiz, por exemplo `mysql://buffet:<MYSQL_PASSWORD>@localhost:3307/buffet_management`. Troque também `JWT_ACCESS_SECRET`.

```bash
cd apps/backend
npm ci
cp .env.example .env
npx prisma migrate deploy     # aplica as migrations
npm run db:seed               # permissões, papéis, serviço "Outro" e usuário administrador
npm run dev                   # http://localhost:3000, com recarga automática
```

Use `migrate deploy` para aplicar as migrations, não `migrate dev`: o `migrate dev` cria um *shadow database*, e o usuário da aplicação (`MYSQL_USER`) não tem permissão para criar bancos (erro P3014). Para criar uma migration nova, veja [Modelo de Dados](Modelo-de-Dados#migrations). O client do Prisma já vem versionado em `src/generated` (com fim de linha LF fixado no `.gitattributes`); rode `npx prisma generate` só depois de alterar o `schema.prisma`.

Neste modo, o seed lê o `apps/backend/.env`: o admin `admin@buffet.local` recebe a senha de `ADMIN_INITIAL_PASSWORD` desse arquivo (`Admin123!` no exemplo), e não a do `.env` da raiz.

Se o stack completo do Compose estiver no ar, pare-o antes (`docker compose stop`), porque ele ocupa a porta 3000.

### 3. Frontend (`apps/frontend`)

```bash
cd apps/frontend
npm ci
npm run dev                   # http://localhost:5173
```

Em desenvolvimento o Vite encaminha `/api` para `http://localhost:3000`, então não é preciso configurar `VITE_API_URL`. No console do navegador, um `400` em `/api/v1/auth/refresh-token` antes do login é esperado: é a tentativa de restaurar a sessão sem cookie.

### 4. Primeiro acesso

O seed cria o usuário `admin@buffet.local` com a senha de `ADMIN_INITIAL_PASSWORD` (mínimo 8 caracteres; o seed falha se ela não estiver definida na primeira execução). Se o administrador já existir, a senha atual é mantida. O usuário administrador é protegido e não pode ser editado pela interface.

## Variáveis de ambiente

### Raiz (`.env`, usado pelo Docker Compose)

| Variável | Descrição | Exemplo |
|---|---|---|
| `MYSQL_ROOT_PASSWORD`, `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD` | Credenciais do MySQL | `buffet_management` |
| `JWT_ACCESS_SECRET` | Segredo de assinatura do JWT (longo e aleatório) | `openssl rand -base64 48` |
| `ADMIN_INITIAL_PASSWORD` | Senha do primeiro login de `admin@buffet.local` | mínimo 8 caracteres |
| `TRUST_PROXY` | Número de proxies reversos na frente da API | `0` local, `1` atrás do Caddy |
| `JWT_ACCESS_TTL` | Validade do token de acesso | `15m` |
| `JWT_REFRESH_TTL_MS` | Validade do refresh token, em ms | `604800000` (7 dias) |
| `CORS_ORIGIN` | Origens permitidas, separadas por vírgula | `http://localhost:8080` |
| `COOKIE_SECURE` | Atributo `Secure` do cookie do refresh token. `false` porque o Compose local serve HTTP | `false` |
| `LOG_LEVEL` | Nível de log do Pino | `info` |
| `NODE_ENV` | Ambiente | `production` |
| `BACKEND_PORT`, `FRONTEND_PORT` | Portas publicadas no host | `3000`, `8080` |
| `VITE_API_URL` | URL da API vista pelo navegador (embutida no build) | `http://localhost:3000` |
| `PROMETHEUS_PORT`, `GRAFANA_PORT` | Portas de observabilidade | `9090`, `3001` |
| `GRAFANA_ADMIN_USER`, `GRAFANA_ADMIN_PASSWORD` | Login do Grafana | |
| `MYSQL_DEV_PORT` | Porta do host em que o `docker-compose.dev.yml` publica o MySQL (modo de desenvolvimento) | `3307` |

### Backend (`apps/backend/.env`)

| Variável | Obrigatória | Padrão |
|---|---|---|
| `DATABASE_URL` | sim | |
| `JWT_ACCESS_SECRET` | sim | |
| `JWT_ACCESS_TTL` | não | `15m` |
| `JWT_REFRESH_TTL_MS` | não | `604800000` |
| `ADMIN_INITIAL_PASSWORD` | só no seed, na criação do administrador | |
| `TRUST_PROXY` | não | `0` |
| `PORT` | não | `3000` |
| `CORS_ORIGIN` | não | `http://localhost:5173` |
| `COOKIE_SECURE` | não | `true` em `NODE_ENV=production`, `false` fora dele |
| `LOG_LEVEL` | não | `info` |
| `NODE_ENV` | não | `development` (ativa logs legíveis com `pino-pretty`) |

### Frontend

| Variável | Descrição | Padrão |
|---|---|---|
| `VITE_API_URL` | URL base da API | vazio (usa o proxy do Vite) |
| `VITE_POLLING_INTERVAL_MS` | Intervalo de atualização automática | `30000` |

## Testes

```bash
# backend: unitários e integração HTTP, com cobertura, e checagem de tipos (também no CI)
cd apps/backend && npm run test:coverage
cd apps/backend && npm run typecheck

# frontend: componentes e páginas, com cobertura, e ESLint sem erros nem avisos (também no CI)
cd apps/frontend && npm run test:coverage
cd apps/frontend && npm run lint

# E2E: jornada completa no navegador (precisa de MySQL)
cd apps/e2e
cp .env.e2e.example .env.e2e    # ajuste E2E_DATABASE_URL; o nome do banco precisa conter "e2e"
npm ci
npm run install:browsers
npm test
```

O banco `E2E_DATABASE_URL` é **apagado e recriado** a cada execução. Nunca aponte para o banco de desenvolvimento. O usuário precisa criar e apagar bancos, como o root do contêiner do modo de desenvolvimento, por exemplo `mysql://root:<MYSQL_ROOT_PASSWORD>@localhost:3307/buffet_management_e2e`.

## Problemas comuns

| Sintoma | Causa provável | Solução |
|---|---|---|
| Backend encerra com "DATABASE_URL não configurada" | `.env` ausente | Copie o `.env.example` |
| Requisições do navegador recebem 403 "Origin não permitida" | A origem do frontend não está em `CORS_ORIGIN` | Inclua a URL exata (protocolo e porta) |
| Login retorna 429 | Limite de 5 tentativas em 15 minutos | Aguarde ou reinicie o backend em desenvolvimento |
| `prisma migrate dev` falha com P3014 | O usuário da aplicação não pode criar o *shadow database* | Use `npx prisma migrate deploy` para aplicar; para criar migrations, use o root |
| MySQL do Compose não sobe na 3307 | Porta ocupada | Defina outra em `MYSQL_DEV_PORT` e ajuste a `DATABASE_URL` |
| Backend não conecta ao banco no modo de desenvolvimento | `DATABASE_URL` com a porta 3306 do exemplo ou senha diferente da do `.env` da raiz | Use a porta 3307 e o `MYSQL_USER`/`MYSQL_PASSWORD` do `.env` da raiz |
| Telas vazias para um usuário novo | O papel dele não tem as permissões necessárias | Ajuste em *Papéis e permissões* |
| Sessão perdida ao recarregar a página | O navegador descartou o cookie `eventospro_rt`: `COOKIE_SECURE=true` em HTTP local, ou a origem do frontend fora de `CORS_ORIGIN` | Use `COOKIE_SECURE=false` em HTTP local e inclua a URL exata do frontend em `CORS_ORIGIN` |
