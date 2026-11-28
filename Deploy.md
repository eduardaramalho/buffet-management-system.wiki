# Deploy

O EventosPro está em produção em **https://eventospro.canadacentral.cloudapp.azure.com**, em uma VM Linux na Microsoft Azure, com deploy contínuo pelo GitHub Actions. Decisões e alternativas no [ADR 0011](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0011-hospedagem-e-deploy.md); passo a passo completo de configuração e operação em [`deploy/README.md`](https://github.com/eduardaramalho/buffet-management-system/blob/main/deploy/README.md).

## Ambientes

| Ambiente | Onde roda | Banco | Como é atualizado |
|---|---|---|---|
| Desenvolvimento | Máquina da desenvolvedora (`npm run dev`) | MySQL do Compose publicado em `127.0.0.1:3307` (`docker-compose.dev.yml`) ou MySQL instalado na máquina | Manual, com recarga automática |
| Local completo | Docker Compose na máquina (`docker-compose.yml`) | Contêiner `mysql` com volume | `docker compose up --build` |
| CI | GitHub Actions (`ubuntu-latest`) | Sem banco nos testes unitários; MySQL de serviço no job E2E | A cada push e pull request |
| **Produção** | VM Azure `vm-eventospro-prod` (`deploy/docker-compose.prod.yml`) | MySQL 8.4 em contêiner, volume persistente e backup diário | Automaticamente, a cada push na `main` que passa por todos os checks |

Configurações de cada ambiente vêm exclusivamente de variáveis de ambiente (ver [Como Rodar](Como-Rodar#variáveis-de-ambiente)). Nenhum segredo fica no repositório.

### Por que não há staging

O Playbook pede ambientes distintos de desenvolvimento e produção/staging. O projeto mantém dois ambientes publicados de fato, desenvolvimento e produção, isolados entre si (Compose, banco e segredos próprios). Não há staging porque a base de produção contém só dados de teste e a estabilidade da versão publicada é garantida pelo pipeline:

- nenhuma versão chega à produção sem passar por `backend`, `frontend`, `e2e` e `sonar`. O E2E roda a jornada completa em navegador real contra backend e MySQL reais, que é o que um staging validaria;
- a imagem publicada é a mesma que passou pelo CI, imutável no GHCR com a tag do SHA, o que permite rollback para qualquer commit anterior;
- o banco tem backup diário e as migrations são aditivas.

Um ambiente de staging (segunda VM com promoção para produção) passa a ser necessário se entrar um cliente real com dados reais, se mais de uma pessoa publicar versões ou se houver migrations destrutivas a ensaiar. Decisão, prós, contras e alternativas no [ADR 0021](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0021-ambientes-desenvolvimento-e-producao-sem-staging.md).

## Endereços de produção

| Serviço | URL |
|---|---|
| Aplicação | https://eventospro.canadacentral.cloudapp.azure.com |
| API | https://eventospro.canadacentral.cloudapp.azure.com/api/v1 |
| Health check | https://eventospro.canadacentral.cloudapp.azure.com/api/v1/health |
| Grafana | https://eventospro.canadacentral.cloudapp.azure.com/grafana |

`/api/v1/metrics` responde 404 de fora; o Prometheus coleta pela rede interna do Docker.

## Infraestrutura

| Recurso | Configuração |
|---|---|
| Provedor | Microsoft Azure, assinatura Azure for Students, com orçamento e alertas no Cost Management |
| Resource group | `rg-eventospro-prod`, região Canada Central |
| Máquina virtual | Ubuntu 24.04 LTS ARM64, `Standard_B2pls_v2` (2 vCPUs, 4 GiB), disco Standard SSD |
| Endereço | IP público estático com rótulo DNS `eventospro.canadacentral.cloudapp.azure.com` |
| Rede | NSG libera somente 80 e 443. A porta 22 fica fechada |
| Contêineres | Caddy, frontend, backend, MySQL, Prometheus e Grafana, com limite de memória, `restart: unless-stopped`, health checks e rotação de logs |
| Imagens | GitHub Container Registry, `linux/arm64`, tag igual ao SHA do commit |
| Identidade do pipeline | Identidade gerenciada `id-eventospro-deploy` com credencial federada (OIDC) para a branch `main` e papel *Virtual Machine Contributor* restrito ao resource group |
| Backup | `mysqldump` diário às 03:30 UTC, compactado, retenção de 7 dias |
| Sistema operacional | Atualizações automáticas de segurança (`unattended-upgrades`) e swap configurados no bootstrap |

A arquitetura dos contêineres está no diagrama de produção em [Arquitetura](Arquitetura#produção-azure).

## Pipeline de CI/CD

```mermaid
flowchart LR
    push["push / PR<br/>em main"] --> be & fe
    be["<b>backend</b><br/>typecheck → testes + cobertura<br/>(85% nas 4 métricas) → build"]
    fe["<b>frontend</b><br/>lint sem avisos → testes + cobertura<br/>(80% nas 4 métricas) → build"]
    be & fe --> e2e["<b>e2e</b><br/>MySQL de serviço → typecheck →<br/>jornada Playwright"]
    be & fe --> sonar["<b>sonar</b><br/>SonarCloud, aguarda<br/>o Quality Gate"]
    e2e & sonar --> deploy["<b>deploy</b><br/>somente push na main"]
    deploy --> img["build e push das<br/>imagens ARM no GHCR"]
    img --> vm["az vm run-command<br/>na VM (OIDC)"]
    vm --> smoke["smoke test<br/>HTTPS"]
```

| Job | O que garante | Falha quando |
|---|---|---|
| `backend` | Tipos do código e dos testes, testes unitários e de integração, thresholds de cobertura e compilação | Erro de tipos, teste quebrado, cobertura abaixo de 85% em linhas, branches, funções ou statements, erro de compilação |
| `frontend` | Lint, testes de componentes, thresholds de cobertura e build de produção | Erro ou aviso do ESLint, teste quebrado, cobertura abaixo de 80% em qualquer das quatro métricas, erro de tipos ou de build |
| `e2e` | A jornada completa funciona em navegador real contra backend e banco reais | Erro de tipos na suíte, qualquer passo da jornada ou erro de JavaScript na página |
| `sonar` | Análise estática com a cobertura dos dois apps | Quality Gate reprovado (`sonar.qualitygate.wait=true`) |
| `deploy` | A versão testada chega à produção e responde | Configuração ausente, deploy não concluído na VM ou smoke test com falha |

Cada job de teste publica a tabela de cobertura no resumo da execução. Artefatos: `backend-coverage`, `frontend-coverage` e `playwright-report`.

### Proteção da `main`

A `main` é protegida por um ruleset versionado em [`.github/rulesets/main.json`](https://github.com/eduardaramalho/buffet-management-system/blob/main/.github/rulesets/main.json): não aceita push direto, force push nem exclusão, e todo merge passa por Pull Request com os checks `backend`, `frontend`, `e2e` e `sonar` aprovados e a branch atualizada com a `main`. Assim, um check vermelho bloqueia o merge, e não só o deploy.

### Sequência do deploy

```mermaid
sequenceDiagram
    participant GH as GitHub Actions
    participant REG as GHCR
    participant AZ as Azure (OIDC)
    participant VM as VM de produção

    GH->>GH: backend, frontend, e2e e sonar aprovados (push na main)
    GH->>REG: build e push backend e frontend (linux/arm64, tag = SHA)
    GH->>GH: gera o .env de produção a partir de secrets e variáveis
    GH->>AZ: azure/login com identidade gerenciada (sem senha)
    GH->>VM: az vm run-command com o bundle deploy/ e o .env
    VM->>REG: login temporário com o token do job e docker compose pull
    VM->>VM: docker compose up --wait (migrations no entrypoint do backend)
    VM->>VM: seed idempotente (node dist/seed.js) e agendamento do backup
    VM-->>GH: marcador DEPLOY_OK
    GH->>VM: smoke test: /api/v1/health 200, página inicial 200, /api/v1/metrics 404
```

O job usa `concurrency` para nunca rodar dois deploys ao mesmo tempo, e um deploy em andamento não é cancelado por um push novo. Por não usar SSH, o deploy atende à exigência do Playbook de ser automatizado e mantém a porta 22 fechada.

### Configuração no GitHub

| Tipo | Nomes |
|---|---|
| Secrets | `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`, `MYSQL_ROOT_PASSWORD`, `MYSQL_PASSWORD`, `JWT_ACCESS_SECRET`, `GRAFANA_ADMIN_PASSWORD`, `ADMIN_INITIAL_PASSWORD`, `SONAR_TOKEN` |
| Variables | `PUBLIC_DOMAIN`, `ACME_EMAIL`, `AZURE_RESOURCE_GROUP`, `AZURE_VM_NAME` |

O `.env` de produção é montado no job, enviado à VM dentro do script do `run-command` e removido do runner ao final.

## Artefatos de implantação

| Arquivo | Onde roda | Função |
|---|---|---|
| [`apps/backend/Dockerfile`](https://github.com/eduardaramalho/buffet-management-system/blob/main/apps/backend/Dockerfile) | CI | Multi-stage; imagem final só com dependências de produção e usuário sem privilégios |
| [`apps/backend/docker-entrypoint.sh`](https://github.com/eduardaramalho/buffet-management-system/blob/main/apps/backend/docker-entrypoint.sh) | VM | `prisma migrate deploy` e início da API |
| [`apps/frontend/Dockerfile`](https://github.com/eduardaramalho/buffet-management-system/blob/main/apps/frontend/Dockerfile) | CI | Build do Vite servido por Nginx |
| [`deploy/docker-compose.prod.yml`](https://github.com/eduardaramalho/buffet-management-system/blob/main/deploy/docker-compose.prod.yml) | VM | Serviços de produção, limites de memória, rotação de logs |
| [`deploy/Caddyfile`](https://github.com/eduardaramalho/buffet-management-system/blob/main/deploy/Caddyfile) | VM | HTTPS, roteamento, cabeçalhos de segurança, bloqueio das métricas |
| [`deploy/scripts/azure-provision.sh`](https://github.com/eduardaramalho/buffet-management-system/blob/main/deploy/scripts/azure-provision.sh) | Cloud Shell, uma vez | Recria VM, IP, regras de rede e identidade do GitHub pela Azure CLI |
| [`deploy/scripts/github-configure.sh`](https://github.com/eduardaramalho/buffet-management-system/blob/main/deploy/scripts/github-configure.sh) | Cloud Shell, uma vez | Cadastra secrets (senhas aleatórias) e variáveis no GitHub |
| [`deploy/scripts/vm-bootstrap.sh`](https://github.com/eduardaramalho/buffet-management-system/blob/main/deploy/scripts/vm-bootstrap.sh) | VM, uma vez | Docker, swap, atualizações automáticas |
| [`deploy/scripts/build-remote-script.sh`](https://github.com/eduardaramalho/buffet-management-system/blob/main/deploy/scripts/build-remote-script.sh) | CI | Empacota a configuração e o `.env` no script enviado à VM |
| [`deploy/scripts/remote-deploy.sh`](https://github.com/eduardaramalho/buffet-management-system/blob/main/deploy/scripts/remote-deploy.sh) | VM, a cada deploy | Pull das imagens, `up`, seed, agendamento do backup |
| [`deploy/scripts/backup-mysql.sh`](https://github.com/eduardaramalho/buffet-management-system/blob/main/deploy/scripts/backup-mysql.sh) | VM, diário | `mysqldump` compactado com retenção de 7 dias |

## Migrations em produção

As migrations são aplicadas automaticamente pelo `docker-entrypoint.sh` (`prisma migrate deploy`), que só executa migrations já versionadas e nunca gera novas. Mudanças de schema que quebram compatibilidade seguem o padrão *expand/contract* ([ADR 0005](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0005-cadastro-de-clientes.md)): primeiro adiciona-se a estrutura nova de forma compatível, depois remove-se a antiga em uma migration posterior.

## Operação

Comandos na VM são executados pelo portal da Azure (**VM → Run command → RunShellScript**), sem SSH.

| Tarefa | Como fazer |
|---|---|
| Ver o estado dos serviços | `cd /opt/eventospro && docker compose -f docker-compose.prod.yml --env-file .env ps` |
| Ver logs do backend | `... logs --tail 100 backend` no mesmo diretório |
| Backup manual | `/opt/eventospro/scripts/backup-mysql.sh` |
| Restaurar um backup | `gunzip -c backups/<arquivo>.sql.gz` enviado ao `mysql` do Compose (comando completo no `deploy/README.md`) |
| Refazer o deploy | Actions → CI → execução da `main` → *Re-run all jobs* |
| Trocar um segredo | Atualizar o secret e refazer o deploy. As senhas do MySQL só valem na criação do volume; depois, é preciso alterá-las também no banco |

### Rollback

1. Reexecutar o pipeline de um commit anterior da `main` (as imagens ficam no GHCR com a tag do SHA) ou reverter o commit e deixar o pipeline publicar.
2. As migrations são aditivas por padrão; quando uma precisar ser revertida, cria-se uma migration corretiva, nunca editando uma já aplicada.
3. Conferir `/api/v1/health` e o dashboard do Grafana após o rollback.

## Limitações conhecidas

- **Ponto único de falha:** uma VM só, sem alta disponibilidade, mitigado por reinício automático, health checks e backup diário.
- **Banco em contêiner:** backup e restauração são responsabilidade do projeto. Azure Database for MySQL fica como evolução.
- **Sem staging:** não há endereço público para testar uma versão antes da produção; a validação equivalente é feita pelo E2E do CI ([ADR 0021](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0021-ambientes-desenvolvimento-e-producao-sem-staging.md)).
- **Endereço:** o rótulo DNS da Azure não é um domínio próprio; um domínio pode ser apontado depois sem mudar a arquitetura.
- **Infraestrutura como código:** a infraestrutura é reproduzível pelo script `azure-provision.sh` (Azure CLI); Terraform fica como evolução.
