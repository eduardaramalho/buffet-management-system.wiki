# Observabilidade

A estratégia de observabilidade combina três sinais: **logs estruturados** para investigar uma requisição específica, **métricas** para acompanhar a saúde da API ao longo do tempo e **auditoria de negócio** para saber quem fez o quê em cada evento.

```mermaid
flowchart LR
    req["Requisição"] --> api["Backend"]
    api -- "log JSON com requestId" --> logs["stdout do contêiner<br/>(docker compose logs)"]
    api -- "/api/v1/metrics" --> prom["Prometheus<br/>scrape a cada 15 s"]
    prom --> graf["Grafana<br/>EventosPro API Overview"]
    api -- "AuditService" --> audit[("audit_logs")]
    audit --> hist["Histórico da<br/>Central do evento"]
```

## Logs estruturados

| Item | Configuração |
|---|---|
| Biblioteca | **Pino** + `pino-http` |
| Formato | JSON em produção; legível (`pino-pretty`) apenas com `NODE_ENV=development` |
| Correlação | Cada requisição recebe um UUID, devolvido no cabeçalho `x-request-id` e gravado em todas as linhas de log daquela requisição |
| Campos por requisição | `requestId`, `method`, `route`, `status`, tempo de resposta |
| Nível | `LOG_LEVEL` (padrão `info`) |
| Erros inesperados | Registrados pelo `errorHandler` com o objeto de erro e o `requestId`; o cliente recebe apenas uma mensagem genérica |
| Falhas do motor de regras | Registradas com o `eventId` quando a execução automática após a confirmação falha |

Para investigar um problema relatado por um usuário, basta pedir o `x-request-id` da resposta (visível nas ferramentas do navegador) e buscá-lo nos logs:

```bash
docker compose logs backend | grep <request-id>
```

Em produção, os contêineres usam o driver `json-file` com rotação de tamanho, e o Caddy também registra os acessos em JSON. Os logs são consultados pelo *Run command* da VM (comandos em [Deploy](Deploy#operação)).

## Health check

`GET /api/v1/health` responde `{ "status": "ok" }`. Ele é usado:

- pelo Docker Compose, para marcar o contêiner do backend como saudável e só então iniciar os serviços que dependem dele (em produção, `docker compose up --wait` só termina com todos saudáveis);
- pelo smoke test do job `deploy`, que exige resposta 200 por HTTPS após cada publicação.

## Métricas

Exportadas no formato Prometheus em `GET /api/v1/metrics` pela biblioteca `prom-client`.

| Métrica | Tipo | Labels | Uso |
|---|---|---|---|
| `http_requests_total` | Counter | `method`, `route`, `status_code` | Volume de requisições e taxa de erros |
| `http_request_duration_seconds` | Histogram | `method`, `route`, `status_code` | Latência por rota (p95, p99) |
| Métricas padrão do Node.js | diversas | | Memória, CPU, event loop, garbage collector |

O label `route` usa o padrão da rota (`/api/v1/events/:id`), não a URL concreta, para não explodir a cardinalidade. Requisições que não casam com nenhuma rota (404, 401 ou 403 de middlewares de router, 429 do rate limit) recebem o valor fixo `unmatched`, para que URLs varridas por bots não criem uma série nova no Prometheus a cada acesso.

## Prometheus e Grafana

Configurados em [`observability/`](https://github.com/eduardaramalho/buffet-management-system/tree/main/observability) e iniciados junto com o Docker Compose, tanto localmente quanto em produção:

- **Prometheus** coleta `backend:3000/api/v1/metrics` a cada 15 s pela rede interna. Em produção, a rota de métricas é bloqueada na borda pelo Caddy e não fica acessível pela internet.
- **Grafana** fica em `http://localhost:3001` localmente e em [`/grafana`](https://eventospro.canadacentral.cloudapp.azure.com/grafana) em produção, com senha forte vinda dos secrets do repositório.
- O Grafana já sobe com o datasource do Prometheus e o dashboard **EventosPro API Overview** provisionados, na pasta *EventosPro*, com atualização automática a cada 30 s. Os painéis desconsideram as próprias coletas do Prometheus (`route!="/api/v1/metrics"`), para que as coletas do próprio Prometheus não apareçam como tráfego da aplicação:

| Painel | Pergunta que responde |
|---|---|
| Requests per second | Quanto a API está sendo usada? |
| 5xx error rate | A API está falhando? |
| Request latency p95 by route | Quais rotas estão lentas? |
| Node process memory | Há vazamento de memória? |

## Auditoria de negócio

Complementa os logs técnicos com o significado de cada operação. Toda ação relevante grava em `audit_logs` o ator, a ação, a entidade e as alterações. Exemplos de ações: `EVENT_CREATED`, `EVENT_STATUS_CHANGED`, `EVENT_RESTORED`, `TEAM_ASSIGNED_TO_EVENT`, `TEAM_AUTO_ASSIGNED`, `TASK_GENERATED`, `TASK_STATUS_CHANGED`, `TASK_COMMENTED`, `CLIENT_UPDATED`, `REPORT_EXPORTED`.

Na interface, a auditoria aparece no **histórico da Central do evento** (20 registros mais recentes), com uma mensagem de negócio em português, o autor e a data; o código interno da ação e o campo `changes` não saem da API. Ações de senha (`USER_PASSWORD_RESET`, `USER_PASSWORD_CHANGED`) são auditadas sem nunca gravar a senha.

## Continuidade e backup

| Mecanismo | Configuração |
|---|---|
| Reinício automático | `restart: unless-stopped` em todos os contêineres de produção |
| Limites de recursos | Limite de memória por contêiner, para que um serviço não derrube os demais |
| Backup do banco | `mysqldump` diário às 03:30 UTC, compactado, retenção de 7 dias |
| Custos | Orçamento e alertas no Cost Management da Azure |

## Próximos passos

- Alertas no Grafana para taxa de erros 5xx e latência p95 acima do aceitável.
- Coleta centralizada dos logs no ambiente de produção (por exemplo, Loki ou o serviço de logs do provedor).
- Métricas de negócio (eventos confirmados, tarefas geradas pelo motor) no mesmo dashboard.
