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

### 1. Banco de dados

Use um MySQL local ou suba apenas o contêiner do banco:

```bash
docker compose up -d mysql
```

Neste caso, publique a porta 3306 do serviço `mysql` no `docker-compose.yml` (ou use um MySQL instalado na máquina).

### 2. Backend (`apps/backend`)

```bash
cd apps/backend
npm ci
cp .env.example .env          # ajuste DATABASE_URL e JWT_ACCESS_SECRET
npx prisma generate
npx prisma migrate dev        # aplica as migrations no banco de desenvolvimento
npm run db:seed               # permissões, papéis, serviço "Outro" e usuário administrador
npm run dev                   # http://localhost:3000, com recarga automática
```

### 3. Frontend (`apps/frontend`)

```bash
cd apps/frontend
npm ci
npm run dev                   # http://localhost:5173
```

Em desenvolvimento o Vite encaminha `/api` para `http://localhost:3000`, então não é preciso configurar `VITE_API_URL`.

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
# backend: unitários e integração HTTP, com cobertura
cd apps/backend && npm run test:coverage

# frontend: componentes e páginas, com cobertura
cd apps/frontend && npm run test:coverage

# E2E: jornada completa no navegador (precisa de MySQL)
cd apps/e2e
cp .env.e2e.example .env.e2e    # o nome do banco precisa conter "e2e"
npm ci
npm run install:browsers
npm test
```

O banco `E2E_DATABASE_URL` é **apagado e recriado** a cada execução. Nunca aponte para o banco de desenvolvimento.

## Problemas comuns

| Sintoma | Causa provável | Solução |
|---|---|---|
| Backend encerra com "DATABASE_URL não configurada" | `.env` ausente | Copie o `.env.example` |
| Requisições do navegador recebem 403 "Origin não permitida" | A origem do frontend não está em `CORS_ORIGIN` | Inclua a URL exata (protocolo e porta) |
| Login retorna 429 | Limite de 5 tentativas em 15 minutos | Aguarde ou reinicie o backend em desenvolvimento |
| Telas vazias para um usuário novo | O papel dele não tem as permissões necessárias | Ajuste em *Papéis e permissões* |
| Sessão perdida ao recarregar a página | O navegador descartou o cookie `eventospro_rt`: `COOKIE_SECURE=true` em HTTP local, ou a origem do frontend fora de `CORS_ORIGIN` | Use `COOKIE_SECURE=false` em HTTP local e inclua a URL exata do frontend em `CORS_ORIGIN` |
