# EventosPro

Sistema web de gestão de serviços e planejamento operacional de eventos para empresas de buffet de pequeno e médio porte.

Projeto de Portfólio (TCC) do curso de Engenharia de Software da Universidade Católica de Santa Catarina.

| | |
|---|---|
| **Autora** | Eduarda Cristina Nunes da Silveira Ramalho ([eduarda.ramalho@catolicasc.edu.br](mailto:eduarda.ramalho@catolicasc.edu.br)) |
| **Linha de projeto** | Web Apps |
| **Proposta (RFC)** | [portfolio_buffet](https://github.com/eduardaramalho/portfolio_buffet) |
| **Aplicação em produção** | [eventospro.canadacentral.cloudapp.azure.com](https://eventospro.canadacentral.cloudapp.azure.com) |
| **Repositório** | [buffet-management-system](https://github.com/eduardaramalho/buffet-management-system) |
| **Release** | [v1.0.0](https://github.com/eduardaramalho/buffet-management-system/releases/tag/v1.0.0)

## O problema

A operação de um evento de buffet envolve dezenas de atividades interdependentes: confirmar fornecedores, separar materiais, montar o salão, escalar cozinha, bar e salão, e assim por diante. Em empresas pequenas e médias, esse planejamento costuma viver em planilhas, anotações e mensagens, e depende da memória de quem já fez eventos parecidos.

As dores levantadas com o stakeholder foram:

| Problema | Causa |
|---|---|
| Tarefas esquecidas | Não existe uma lista padronizada de atividades por tipo de serviço |
| Atrasos operacionais | Falta acompanhamento do andamento das etapas do evento |
| Baixa visibilidade | Informações dispersas dificultam a tomada de decisão |
| Retrabalho | Comunicação ineficiente entre equipes e setores |

Problema de pesquisa (RFC): *como um sistema web pode estruturar e automatizar o planejamento operacional de eventos em empresas de buffet de pequeno e médio porte, de modo a reduzir falhas operacionais e melhorar o controle das atividades?*

## A solução

O EventosPro centraliza clientes, eventos, serviços contratados, equipes e tarefas em uma única plataforma. O diferencial é o **motor de regras de negócio condicionais**: o gestor cadastra regras do tipo *"se o evento for um casamento com mais de 150 convidados e tiver serviço de bar, então gere estas tarefas e aloque uma equipe de bar"*. Quando o evento é confirmado, o sistema avalia as regras, gera as tarefas com prazos calculados a partir da data do evento, aloca automaticamente as equipes disponíveis e atribui cada tarefa à equipe responsável. Eventos já realizados podem ser replicados como base de novos eventos.

> O motor é baseado em lógica condicional estruturada. Não há uso de inteligência artificial ou aprendizado de máquina.

```mermaid
flowchart LR
    A["1. Entrada de dados<br/><i>clientes, eventos,<br/>serviços, equipes</i>"] --> B["2. Planejamento<br/><i>evento confirmado</i>"]
    B --> C["3. Motor de regras<br/><i>gera tarefas e<br/>aloca equipes</i>"]
    C --> D["4. Gestão operacional<br/><i>quadro de tarefas,<br/>Central do evento</i>"]
    D --> E["5. Dashboard e relatórios<br/><i>indicadores e<br/>exportação</i>"]
```

## Fluxos de negócio

O sistema implementa três fluxos de negócio completos, do início ao fim (exigência da linha Web Apps):

1. **Planejamento de um evento:** cadastrar cliente, criar evento com serviços do catálogo (ou replicar um evento anterior), alocar equipes (com detecção de conflito de agenda) e confirmar o evento.
2. **Automação operacional:** cadastrar regras condicionais, confirmar o evento, gerar tarefas, alocar equipes e atribuir cada tarefa à equipe responsável automaticamente, tratar alertas de falta de equipe e ajustar o planejamento manualmente.
3. **Execução e análise:** acompanhar tarefas no quadro e na Central do evento (inclusive pelo colaborador), mover o status arrastando os cards, registrar comentários, concluir o evento e analisar dashboard e relatórios (com exportação CSV/PDF).

Os três fluxos estão cobertos de ponta a ponta pelo teste E2E [`jornada-evento.spec.ts`](https://github.com/eduardaramalho/buffet-management-system/blob/main/apps/e2e/tests/jornada-evento.spec.ts).

## Stack

| Camada | Tecnologias |
|---|---|
| Frontend | React 19, TypeScript, Vite, React Router 7, Axios, Zod (formulários), @dnd-kit (quadro de tarefas) |
| Backend | Node.js 24, Express 5, TypeScript, Zod 4, Pino |
| Banco de dados | MySQL 8, Prisma 7 (ORM e migrations) |
| Testes | Jest + Supertest (backend), Vitest + Testing Library (frontend), Playwright (E2E) |
| Qualidade | GitHub Actions (com a `main` protegida por ruleset), SonarCloud, ESLint |
| Infraestrutura | Docker, Docker Compose, Caddy (HTTPS), Microsoft Azure (VM Linux ARM), GitHub Container Registry |
| Gestão do projeto | Jira (espaço EventosPro, chave KAN) |
| Observabilidade | Pino (logs JSON), Prometheus, Grafana |

## Navegue pela Wiki

| Página | Conteúdo |
|---|---|
| [Requisitos](Requisitos) | Perfis, requisitos funcionais e não funcionais, regras de negócio, fora do escopo |
| [Histórias de Usuário](Historias-de-Usuario) | User stories com critérios de aceite e rastreabilidade até o código |
| [Casos de Uso](Casos-de-Uso) | Diagrama de casos de uso, fluxos principais e alternativos |
| [Arquitetura](Arquitetura) | Diagramas C4 (contexto, contêineres e componentes) e organização em camadas |
| [Motor de Regras](Motor-de-Regras) | Funcionamento detalhado da principal inovação do projeto |
| [Modelo de Dados](Modelo-de-Dados) | Diagrama entidade-relacionamento e decisões de modelagem |
| [API](API) | Convenções, autenticação, erros e catálogo de endpoints |
| [Segurança e LGPD](Seguranca-e-LGPD) | Autenticação, RBAC, proteções OWASP e tratamento de dados pessoais |
| [Decisões Técnicas](Decisoes-Tecnicas) | ADRs e demais decisões de arquitetura |
| [Como Rodar](Como-Rodar) | Ambiente de desenvolvimento local, com e sem Docker |
| [Deploy](Deploy) | Ambientes, pipeline CI/CD e instruções de implantação |
| [Qualidade e Testes](Qualidade-e-Testes) | TDD, cobertura, análise estática e testes E2E |
| [Observabilidade](Observabilidade) | Logs estruturados, health check, métricas e dashboards |
| [Design System](Design-System) | Identidade visual, tokens e componentes |
| [Rastreabilidade RFC](Rastreabilidade-RFC) | O que a RFC propôs e onde isso está no sistema |
