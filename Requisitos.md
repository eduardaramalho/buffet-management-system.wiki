# Requisitos

Os requisitos foram levantados em entrevistas semiestruturadas com o stakeholder (empresa de buffet) e formalizados na [RFC](https://github.com/eduardaramalho/portfolio_buffet). Esta página consolida o que a RFC propôs e o que foi refinado durante o desenvolvimento.

Legenda de situação: ✅ implementado · 🟡 parcial · ⏳ planejado

## Perfis de usuário

O controle de acesso é baseado em **permissões** (RBAC), não em nomes de papel. Os papéis abaixo são criados pelo seed e podem ser ajustados pela tela *Papéis e permissões*.

| Papel | Quem é | O que faz hoje (seed) |
|---|---|---|
| `admin` | Proprietário ou gestor responsável pelo buffet | Acesso total: usuários (incluindo redefinição de senha), papéis, clientes, eventos (incluindo replicação e restauração), serviços, equipes, colaboradores, regras, tarefas, dashboard e relatórios. É um papel protegido: não pode ser editado nem excluído, e usuários administradores não podem ser editados nem inativados pela interface |
| `gestor` | Pessoa que organiza a operação | Usuários (listar, ver, editar), clientes e histórico de auditoria |
| `colaborador` | Pessoa que executa as tarefas e tem acesso ao sistema | Consultar eventos, a Central do evento e o quadro de tarefas, e mover o status das tarefas. Não cria, edita nem exclui nada ([ADR 0013](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0013-perfil-colaborador-e-pagina-inicial-por-permissao.md)) |

Depois do login, cada usuário abre na primeira tela do menu que o seu papel permite (por exemplo, o gestor em Clientes e o colaborador em Eventos). A matriz de permissões do seed é a fonte da verdade e é reaplicada a cada deploy.

Os membros das equipes (cozinheiros, garçons, bartenders) **não** são usuários do sistema. Eles são cadastrados como `Colaborador` e agrupados em equipes ([ADR 0002](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0002-decisoes-equipes-e-alocacao.md)).

## Requisitos funcionais

### Acesso e administração

| ID | Requisito | Situação |
|---|---|---|
| RF01 | O sistema deve permitir que o usuário se autentique com e-mail e senha, mantenha a sessão com renovação de token e encerre a sessão. | ✅ |
| RF02 | O sistema deve permitir que o administrador redefina a senha de um usuário com uma senha temporária de validade limitada, obrigando o usuário a trocá-la no próximo login. | ✅ ([ADR 0012](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0012-recuperacao-de-senha-por-redefinicao-administrativa.md)) |
| RF03 | O sistema deve permitir que o administrador cadastre, edite, ative, inative e exclua (logicamente) usuários. | ✅ |
| RF04 | O sistema deve permitir que o administrador crie papéis e atribua ou revogue permissões. | ✅ |

### Entrada de dados

| ID | Requisito | Situação |
|---|---|---|
| RF05 | O sistema deve permitir que o gestor cadastre clientes pessoa física ou jurídica, com validação de CPF ou CNPJ (inclusive CNPJ alfanumérico). | ✅ |
| RF06 | O sistema deve permitir que o gestor mantenha um catálogo de serviços contratáveis (buffet, bar, decoração etc.), com nome único e um serviço genérico "Outro" com rótulo livre. | ✅ Tela *Serviços* ([ADR 0009](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0009-gestao-do-catalogo-de-servicos.md)) |
| RF07 | O sistema deve permitir que o gestor cadastre eventos com cliente, nome, data e hora de início e fim, local, tipo de evento, número de convidados, serviços contratados e observações. | ✅ |
| RF08 | O sistema deve controlar o ciclo de vida do evento (Planejamento, Confirmado, Em andamento, Concluído, Cancelado), aceitando apenas transições válidas. | ✅ |
| RF26 | O sistema deve permitir que o gestor consulte os eventos excluídos e os restaure como estavam. | ✅ |
| RF09 | O sistema deve permitir que o gestor cadastre colaboradores e altere seu status (ativo/inativo). | ✅ |
| RF10 | O sistema deve permitir que o gestor cadastre equipes com especialidade (cozinha, salão, bar, decoração, limpeza, cerimonial, outro), adicione membros e indique um líder. | ✅ |
| RF11 | O sistema deve permitir que o gestor aloque equipes a eventos, bloqueando alocações com conflito de agenda. | ✅ |

### Motor de regras

| ID | Requisito | Situação |
|---|---|---|
| RF12 | O sistema deve permitir que o gestor cadastre regras com condições (tipos de evento, faixa de convidados, serviços exigidos), requisitos de equipe por especialidade e modelos de tarefa com prazo relativo à data do evento. | ✅ |
| RF13 | O sistema deve permitir que o gestor visualize, antes da confirmação, quais regras se aplicam a um evento. | ✅ |
| RF14 | O sistema deve gerar automaticamente as tarefas, alocar as equipes exigidas e atribuir cada tarefa à equipe responsável quando um evento for confirmado. | ✅ ([ADR 0010](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0010-atribuicao-automatica-de-tarefas.md)) |
| RF15 | O sistema deve permitir que o gestor reaplique as regras de um evento sem duplicar tarefas ou alocações. | ✅ |
| RF16 | O sistema deve gerar uma tarefa de alerta quando não houver equipe disponível para um requisito de regra. | ✅ |

### Gestão operacional

| ID | Requisito | Situação |
|---|---|---|
| RF17 | O sistema deve permitir que o gestor crie, edite e exclua tarefas manualmente, complementando o que foi gerado pelo motor. | ✅ |
| RF18 | O sistema deve permitir que o usuário atualize o status das tarefas (Pendente, Em andamento, Concluída, Cancelada). | ✅ |
| RF19 | O sistema deve exibir as tarefas em um quadro com filtros e atualização automática. | ✅ (polling a cada 30 s) |
| RF20 | O sistema deve oferecer uma visão consolidada do evento (Central do evento) com cliente, serviços, equipes, tarefas, progresso, regras aplicadas e histórico. | ✅ |
| RF21 | O sistema deve registrar o histórico de execução de cada evento (criação, alterações, mudanças de status, tarefas geradas, alocações). | ✅ |

### Dashboard e relatórios

| ID | Requisito | Situação |
|---|---|---|
| RF22 | O sistema deve exibir ao gestor um dashboard com indicadores do mês, próximos eventos e tarefas por status. | ✅ |
| RF23 | O sistema deve gerar relatórios de eventos realizados, tarefas executadas e desempenho das equipes, com filtros por período, status, tipo, cliente, equipe e origem. | ✅ |
| RF24 | O sistema deve permitir exportar os relatórios em CSV e PDF. | ✅ |
| RF25 | O sistema deve permitir reutilizar a configuração de um evento anterior como base para um novo evento, com revisão do que é copiado. | ✅ ([ADR 0008](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0008-replicacao-de-eventos.md)) |

## Requisitos não funcionais

| ID | Categoria | Requisito | Como é atendido |
|---|---|---|---|
| RNF01 | Segurança | Senhas armazenadas com hash forte | bcrypt com custo 12 |
| RNF02 | Segurança | Sessão com token de curta duração e renovação | JWT de acesso (15 min) e refresh token opaco (7 dias), rotacionado a cada uso e guardado como hash SHA-256 |
| RNF03 | Segurança | Autorização por permissão em todas as rotas protegidas | Middlewares `authenticate` e `authorize(permissão)` |
| RNF04 | Segurança | Proteção contra força bruta e abuso | Rate limit global (600 req/15 min por IP), login (5/15 min) e troca de senha (5/h), com o IP real do cliente lido atrás do proxy (`TRUST_PROXY`) |
| RNF05 | Segurança | Entradas validadas e cabeçalhos de segurança | Zod em todos os controllers, Helmet, CORS com lista de origens |
| RNF06 | Rastreabilidade | Operações relevantes auditadas | `AuditService` grava ator, ação, entidade e alterações |
| RNF07 | Integridade | Nenhum dado de negócio é apagado fisicamente | Soft delete (`deletedAt`) em usuários, clientes, eventos, serviços, equipes, colaboradores, regras e tarefas |
| RNF08 | Privacidade | Conformidade com a LGPD | Minimização de dados na auditoria e nos relatórios (ver [Segurança e LGPD](Seguranca-e-LGPD)) |
| RNF09 | Desempenho | Relatórios com custo previsível | Número fixo de consultas por relatório (sem N+1), paginação (até 100 itens) e período máximo de 366 dias |
| RNF10 | Usabilidade | Telas operacionais atualizadas sem recarregar | Polling de 30 s que pausa com a aba oculta ([ADR 0004](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0004-polling-para-atualizacao-automatica.md)) |
| RNF11 | Manutenibilidade | Código testado e analisado | Cobertura mínima de 75% no backend e 25% no frontend; o CI exige 85% e 80% nas quatro métricas, e o Quality Gate do SonarCloud reprova o pipeline ([ADR 0007](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0007-politica-de-qualidade-e-cobertura.md)) |
| RNF12 | Portabilidade | Execução reproduzível | Docker e Docker Compose para todos os serviços |
| RNF13 | Observabilidade | Operação monitorável | Logs JSON com `x-request-id`, health check, métricas Prometheus e dashboard Grafana |
| RNF14 | Disponibilidade | Aplicação acessível publicamente durante a avaliação | VM na Azure com HTTPS, health checks, reinício automático dos contêineres e backup diário do banco ([Deploy](Deploy)) |

## Regras de negócio

| ID | Regra |
|---|---|
| RN01 | O status inicial de um evento é Planejamento. Transições permitidas: Planejamento → Confirmado ou Cancelado; Confirmado → Em andamento ou Cancelado; Em andamento → Concluído ou Cancelado. Concluído e Cancelado são terminais. |
| RN02 | Cancelar um evento Confirmado ou Em andamento, ou alterar data ou local de um evento Confirmado, exige motivo. |
| RN03 | Um evento aceita no máximo 5.000 convidados e, a partir do cadastro de clientes, precisa estar vinculado a um cliente ativo. |
| RN04 | Eventos concluídos não podem ser excluídos. |
| RN05 | O documento do cliente é validado pelos dígitos verificadores (CPF para PF, CNPJ para PJ) e é único entre todos os clientes, inclusive os excluídos. |
| RN06 | Um cliente não pode ser excluído enquanto tiver eventos não concluídos e não cancelados. |
| RN07 | Uma equipe tem no máximo um líder. Um colaborador pode pertencer a várias equipes. |
| RN08 | Equipes inativas mantêm o histórico, mas não podem ser alocadas a novos eventos. |
| RN09 | Uma equipe não pode ser alocada a dois eventos com horários sobrepostos (resposta 409). Evento sem horário de término ocupa o dia inteiro. |
| RN10 | Equipes não podem ser alocadas a eventos Concluídos ou Cancelados. |
| RN11 | Uma regra casa com o evento quando todas as suas condições preenchidas são satisfeitas. Condição vazia não restringe. |
| RN12 | Confirmar um evento dispara o motor de regras. Uma falha no motor não desfaz a confirmação; o evento pode ser reprocessado manualmente. |
| RN13 | Cada regra é aplicada uma única vez por evento. O reprocessamento forçado de uma regra apenas completa o que ainda não existe. |
| RN14 | O prazo de uma tarefa gerada é a data do evento menos os dias definidos no modelo. Modelo sem dias gera tarefa sem prazo. |
| RN15 | Faltando equipe disponível para um requisito, o motor cria uma tarefa de alerta sem equipe, em vez de falhar. |
| RN16 | O título de uma tarefa gerada por regra não pode ser alterado (faz parte da chave de idempotência). |
| RN17 | Uma tarefa só pode ser atribuída a uma equipe ativa e já alocada ao evento. |
| RN21 | O modelo de tarefa de uma regra pode indicar uma especialidade, que precisa estar entre os requisitos de equipe da própria regra. Na geração, a tarefa vai para a equipe ativa dessa especialidade alocada ao evento com menos tarefas em aberto (empate: a alocada primeiro). Sem equipe, a tarefa nasce sem equipe. |
| RN22 | Na replicação, nome e data do novo evento são sempre informados de novo e a réplica nasce em Planejamento. Tarefas geradas por regra não são copiadas (o motor as gera na confirmação); tarefas manuais são copiadas como Pendentes, com prazo deslocado pela mesma distância até o evento. |
| RN23 | Na replicação, equipes do evento de origem só são copiadas se estiverem disponíveis na nova data; qualquer indisponibilidade recusa a operação inteira (409) listando todas as equipes em conflito. |
| RN24 | O nome de um serviço é único entre os serviços ativos, sem diferenciar maiúsculas, minúsculas e acentos. O serviço "Outro" é único, criado pelo seed e não pode ser excluído. O tipo de um serviço (padrão ou rótulo livre) não muda depois de criado. |
| RN18 | Tarefas não podem ser criadas em eventos terminais. Tarefas Concluídas ou Canceladas não podem ser editadas, excluídas nem voltar a Pendente ou Em andamento. |
| RN19 | Usuários administradores e o papel `admin` são protegidos contra edição, inativação, exclusão e redefinição de senha pela interface. |
| RN25 | A senha temporária gerada pelo administrador vale 24 horas. Enquanto o usuário não a troca, o backend recusa qualquer rota protegida (403 `PASSWORD_CHANGE_REQUIRED`), exceto o perfil e a própria troca. Redefinir ou trocar a senha revoga todas as sessões do usuário. |
| RN26 | A edição de um usuário não altera a senha: ela só muda pela redefinição do administrador ou pela troca feita pelo próprio usuário. |
| RN20 | Toda exportação de relatório é auditada com tipo, formato, filtros e número de linhas. |

## Fora do escopo

Conforme a seção 5 da RFC, não fazem parte desta versão:

- Integração com sistemas financeiros e comerciais (orçamentos, contratos, pagamentos).
- Suporte a múltiplas empresas (multi-tenant).
- Notificações automáticas (e-mail, push, WhatsApp) para as equipes.
- Aplicativo móvel.
- Sugestão de tarefas por análise de dados históricos ou aprendizado de máquina.
