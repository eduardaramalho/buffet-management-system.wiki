# Rastreabilidade RFC

Esta página liga o que foi proposto na [RFC](https://github.com/eduardaramalho/portfolio_buffet) (PAC Extensionista VII, 2026/1) ao que está implementado, e confere o projeto contra os critérios da linha **Web Apps** do [Portfolio Playbook](https://github.com/CatolicaSC-Portfolio/The-Portfolio-Playbook).

Legenda: ✅ atendido · 🟡 parcial · ⏳ pendente · ➖ não realizado nesta entrega

## Módulos da proposta (RFC, Figura 1)

| Módulo da RFC | O que a RFC descreve | Implementação |
|---|---|---|
| 1. Entrada de dados | Cadastro de cliente, data, local, convidados, serviços contratados e configurações | ✅ Módulos `clients` e `events`, catálogo de serviços |
| 2. Planejamento operacional | Estruturar as informações do evento e definir as atividades | ✅ Ciclo de vida do evento, alocação de equipes, Central do evento |
| 3. Motor de regras | Determinar tarefas, equipes responsáveis, recursos e sequência a partir de condições | ✅ Módulos `rules` e `tasks` ([Motor de Regras](Motor-de-Regras)). Recursos são expressos como equipes por especialidade; a sequência, pelo prazo relativo de cada tarefa |
| 4. Gestão operacional | Acompanhar execução, atualizar status, consultar informações do evento | ✅ Quadro de tarefas, Central do evento, atualização automática |
| 5. Dashboard do gestor | Indicadores, progresso e histórico de execução | ✅ Módulo `dashboard` (inclui tarefas atrasadas) e histórico por evento. O gestor abre no Dashboard ([ADR 0018](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0018-gestor-com-acesso-completo-e-admin-protegido.md)) |

## Funcionalidades citadas no texto da RFC

| Trecho da RFC | Implementação |
|---|---|
| Geração automática de tarefas conforme o tipo de serviço contratado (seção 2) | ✅ RF14 |
| Atribuição automática às equipes responsáveis (seção 3.1) | ✅ Equipes alocadas ao evento e cada tarefa atribuída à equipe da especialidade indicada no modelo ([ADR 0010](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0010-atribuicao-automatica-de-tarefas.md)) |
| Acompanhamento em tempo real (seção 3.1.1) | ✅ Atualização automática a cada 30 s ([ADR 0004](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0004-polling-para-atualizacao-automatica.md)) |
| Histórico de execução (Tabela 1) | ✅ RF21 |
| Ajustes manuais no planejamento gerado (seção 3.1) | ✅ RF17 |
| Reutilização de configurações de eventos anteriores (seção 3.1) | ✅ RF25, replicação de eventos ([ADR 0008](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0008-replicacao-de-eventos.md)) |
| Relatórios sobre eventos, tarefas e desempenho das equipes (seção 4) | ✅ RF23 e RF24 |
| Gestão de equipes (Tabela 1) | ✅ RF09 a RF11 |
| Gestores e colaboradores acompanham a execução e atualizam o status das atividades (seção 3.1) | ✅ Gestor com acesso operacional completo ([ADR 0018](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0018-gestor-com-acesso-completo-e-admin-protegido.md)) e perfil `colaborador` com consulta de eventos e tarefas, mudança de status e comentários ([ADR 0013](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0013-perfil-colaborador-e-pagina-inicial-por-permissao.md), [ADR 0017](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0017-quadro-de-tarefas-arraste-e-comentarios.md)) |
| Melhorar a comunicação entre os envolvidos na execução dos eventos (seção 4) | ✅ Comentários na tarefa, visíveis a todos que acompanham o quadro (RF27) |

## Hipótese e métricas de avaliação

A RFC propõe verificar a hipótese por indicadores. Todos os indicadores quantitativos já são calculados pelo sistema:

| Indicador da RFC | Onde é medido |
|---|---|
| Frequência de tarefas esquecidas | Relatório de tarefas: tarefas Pendentes ou Em andamento com prazo vencido |
| Tempo de resposta na atribuição de atividades | Relatório de tarefas: tempo médio entre criação e atribuição, separado por origem (regra ou manual) |
| Capacidade de gerar corretamente as tarefas a partir das regras | Testes automatizados do motor e jornada E2E |
| Precisão no acompanhamento do status | Testes de transição de status e jornada E2E |
| Percepção de usabilidade | ➖ O questionário com usuários do stakeholder não foi aplicado nesta entrega |

## Objetivos específicos

| Objetivo (RFC) | Evidência |
|---|---|
| Identificar e modelar os processos operacionais | [Casos de Uso](Casos-de-Uso), [Requisitos](Requisitos) |
| Levantar e especificar requisitos funcionais e não funcionais | [Requisitos](Requisitos), [Histórias de Usuário](Historias-de-Usuario) |
| Modelar o sistema (casos de uso e arquitetura) | [Casos de Uso](Casos-de-Uso), [Arquitetura](Arquitetura), [Modelo de Dados](Modelo-de-Dados) |
| Desenvolver o cadastro e a gestão de eventos | Módulos `clients`, `events`, `teams` |
| Implementar a geração de tarefas baseada em regras | Módulos `rules` e `tasks` |
| Desenvolver o acompanhamento e controle das atividades | Quadro de tarefas, Central do evento, dashboard |
| Avaliar a solução (organização, falhas, usabilidade) | Relatórios com os indicadores da hipótese; ➖ questionário de usabilidade não aplicado nesta entrega |

## Conformidade com o Portfolio Playbook (Web Apps)

### Obrigatório

| Critério | Situação | Evidência |
|---|---|---|
| Hospedagem em ambiente acessível publicamente | ✅ | VM na Azure com HTTPS ([Deploy](Deploy)) |
| Funcionalidades completas e reais conforme a RFC | ✅ | [Requisitos](Requisitos) |
| Interface funcional, navegável e com usabilidade básica | ✅ | Frontend React, jornada E2E |
| Arquitetura definida e código modular | ✅ | [Arquitetura](Arquitetura) |
| Repositório com histórico de commits | ✅ | Commits por módulo no padrão Conventional Commits, integrados por Pull Request com a `main` protegida por ruleset |
| Pipeline de CI/CD | ✅ | CI completo e deploy contínuo na `main` ([Deploy](Deploy)) |
| Documentação mínima: requisitos, casos de uso ou user stories, C4, deploy | ✅ | Esta Wiki |
| Cobertura de testes com TDD: 75% backend, 25% frontend | ✅ | 98,7% e 97,1% de linhas (medição de 27/11/2026); CI exige 85% e 80% nas quatro métricas ([Qualidade e Testes](Qualidade-e-Testes)) |
| Análise estática de código e segurança | ✅ | SonarCloud no CI, com Quality Gate reprovando o pipeline, além de ESLint sem avisos e checagem de tipos no CI |
| Ferramenta de monitoramento ou observabilidade | ✅ | Prometheus + Grafana ([Observabilidade](Observabilidade)) |
| Ao menos três fluxos de negócio completos | ✅ | [Home](Home#fluxos-de-negócio) |
| Documentação em Wiki junto ao repositório | ✅ | Esta Wiki |
| Deploy via CI/CD | ✅ | Job `deploy` com OIDC e `run-command`, sem SSH |
| Ambientes distintos de desenvolvimento e produção/staging | ✅ | `docker-compose.yml` local e `deploy/docker-compose.prod.yml` na Azure, com banco e segredos próprios; sem staging, porque a produção só tem dados de teste e todo deploy passa antes pelos checks e pelo E2E do CI ([ADR 0021](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0021-ambientes-desenvolvimento-e-producao-sem-staging.md), [Deploy](Deploy#por-que-não-há-staging)) |

### Desejável

| Critério | Situação | Evidência |
|---|---|---|
| Framework moderno com boas práticas | ✅ | React 19, Express 5 |
| Integração com APIs externas | ⏳ | Não há integração externa nesta versão |
| Banco de dados com persistência real | ✅ | MySQL 8 |
| Responsividade | 🟡 | Breakpoints em 900, 760 e 700 px e em telas baixas (720 px de altura), barra lateral recolhível; uso no celular validado no E2E (passo 22) |
| Testes de integração | ✅ | Supertest e Playwright |
| Práticas de segurança (HTTPS, validação de entradas) | ✅ | HTTPS com HSTS no Caddy, validação com Zod |
| Estratégia de cache | ⏳ | Não utilizada |
| Containerização | ✅ | Docker e Docker Compose |

### Diferenciais

| Critério | Situação | Evidência |
|---|---|---|
| Dashboards com visualização de dados | ✅ | Dashboard do gestor e relatórios com gráficos |
| Camada de segurança (JWT, proteção contra XSS/CSRF) | ✅ | JWT com refresh rotacionado em cookie `HttpOnly` e `SameSite=Strict`, access token só em memória, Helmet, CORS restrito ([Segurança e LGPD](Seguranca-e-LGPD)) |
| Design System ou biblioteca de componentes próprios | ✅ | [Design System](Design-System) |
| Testes de usabilidade com usuários reais | ➖ | Não realizados nesta entrega |
| Autenticação robusta (OAuth2, MFA) | ⏳ | |
| Suporte multilíngue | ⏳ | |
| Domínio próprio | ⏳ | Usa o rótulo DNS da Azure |
| Mensageria assíncrona | ⏳ | |
| Infraestrutura como código | 🟡 | Script de provisionamento pela Azure CLI (`azure-provision.sh`); Terraform como evolução |

### Práticas a evitar e proibidas

| Item do Playbook | Situação no projeto |
|---|---|
| Banco em disco (H2, SQLite) | Não utilizado (MySQL) |
| Plataformas no-code ou backend automatizado | Não utilizado; backend próprio |
| Documentação em Notion ou Obsidian | Não utilizado; Wiki do GitHub e `docs/adr` |
| Deploy manual via SSH/FTP | Não utilizado; deploy pelo pipeline com `az vm run-command`, porta 22 fechada |
| Vercel, Netlify, Render, Firebase | Não utilizados; VM própria na Azure |
| Código concentrado em um único arquivo | Não; módulos em camadas |
| Temas impedidos (cardápio, estoque, tele-entrega, financeiro) | Não se aplica |
