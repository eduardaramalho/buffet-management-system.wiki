# Segurança e LGPD

## Autenticação

| Mecanismo | Implementação |
|---|---|
| Senhas | Hash **bcrypt** com custo 12. Mínimo de 8 caracteres. |
| Token de acesso | **JWT** assinado com `JWT_ACCESS_SECRET`, validade padrão de 15 min (`JWT_ACCESS_TTL`). |
| Refresh token | Valor opaco de 32 bytes aleatórios (`crypto.randomBytes`), guardado no banco apenas como hash **SHA-256**, validade padrão de 7 dias. **Rotacionado** a cada renovação e revogado no logout. Registra o IP de criação. Trafega só em cookie ([ADR 0020](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0020-refresh-token-em-cookie-httponly.md)), nunca no corpo das respostas. |
| Recuperação de senha | Feita por quem tem `users:reset-password`, o administrador ou o gestor ([ADR 0012](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0012-recuperacao-de-senha-por-redefinicao-administrativa.md)): o sistema gera uma senha temporária de 12 caracteres (`crypto.randomInt`, sem caracteres ambíguos), exibida uma única vez, gravada só como hash e válida por 24 horas. Não há envio de e-mail nem token em log. |
| Troca obrigatória | O access token carrega a claim `mustChangePassword`; enquanto ela for verdadeira, o `authenticate` recusa qualquer rota (403 `PASSWORD_CHANGE_REQUIRED`), exceto `GET /auth/me` e `POST /auth/change-password`. Uma rota nova já nasce bloqueada. |
| Revogação de sessões | Redefinir ou trocar a senha grava o hash e revoga todos os refresh tokens do usuário na mesma transação. |
| Edição de usuário | Não altera a senha: o schema é estrito e só aceita `name` e `email` (422 para outros campos), impedindo que quem tem `users:update` assuma a conta de outra pessoa. |
| Mensagens de erro | Login inválido retorna sempre "Credenciais inválidas", sem indicar se o e-mail existe ou se o usuário está inativo. |
| Armazenamento no navegador | Access token apenas em memória, nunca em `localStorage`. Refresh token no cookie `eventospro_rt`, `HttpOnly` (o JavaScript não lê), `Secure` em produção (`COOKIE_SECURE`), `SameSite=Strict` e `Path=/api/v1/auth`. Ao recarregar a página, o frontend renova a sessão pelo cookie ([ADR 0020](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0020-refresh-token-em-cookie-httponly.md)). |
| CSRF | O cookie é `SameSite=Strict` e só acompanha as rotas de autenticação; origens fora de `CORS_ORIGIN` recebem 403. As demais rotas usam o access token no cabeçalho `Authorization`, que o navegador não envia sozinho. |

## Autorização (RBAC)

O controle de acesso é **baseado em permissões**: as rotas exigem chaves como `events:create` ou `reports:view`, e nunca comparam o nome do papel. Isso permite criar papéis novos pela interface sem alterar código.

```mermaid
flowchart LR
    U["Usuário"] -->|N:N| R["Papel"]
    R -->|N:N| P["Permissão<br/><i>recurso:ação</i>"]
    P --> A["authorize('events:create')"]
```

- **Backend:** middleware `authenticate` valida o JWT; `authorize(permissão)` consulta as permissões efetivas do usuário e responde 403 quando falta a permissão.
- **Frontend:** `ProtectedRoute` e `hasPermission` escondem menus e bloqueiam rotas, apenas como experiência de uso. A decisão final é sempre do backend.
- **Entidades protegidas:** o papel `admin` (`is_protected`) não pode ser editado nem excluído, e usuários com esse papel não podem ser editados, inativados, excluídos nem ter a senha redefinida. O papel protegido também não é atribuído na criação de usuário, então ninguém vira admin pela tela. As travas ficam no `UserService` (valem para a API inteira) e a interface só as reflete.
- **Própria conta:** ninguém desativa, exclui ou redefine a própria senha pela tela de usuários (403). A própria senha muda só pela troca, que exige a senha atual.

### Permissões por papel (seed)

| Permissões | admin | gestor | colaborador |
|---|:-:|:-:|:-:|
| `users:*` (inclui `users:reset-password`) | ✔ | ✔ | |
| `roles:list`, `roles:read` | ✔ | ✔ | |
| `roles:create`, `roles:update`, `roles:delete`, `roles:manage-permissions` | ✔ | | |
| `audit:read`, `dashboard:view`, `reports:view` | ✔ | ✔ | |
| `clients:*`, `services:*` | ✔ | ✔ | |
| `events:list`, `events:read` | ✔ | ✔ | ✔ |
| Demais `events:*` (inclui `events:replicate` e `events:restore`) | ✔ | ✔ | |
| `teams:*`, `collaborators:manage`, `rules:*` | ✔ | ✔ | |
| `tasks:list`, `tasks:read`, `tasks:update-status`, `tasks:comment` | ✔ | ✔ | ✔ |
| `tasks:create`, `tasks:update`, `tasks:delete` | ✔ | ✔ | |

O gestor é derivado do admin no código (`adminPermissions` menos `ROLE_MANAGEMENT_PERMISSIONS`), para que uma permissão nova do admin chegue também ao gestor ([ADR 0018](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0018-gestor-com-acesso-completo-e-admin-protegido.md)). `GET /auth/me` não exige permissão, então o colaborador carrega o próprio perfil sem ler os outros usuários. O seed reaplica essa matriz a cada deploy e remove dos papéis as permissões que saíram dela ([ADR 0013](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0013-perfil-colaborador-e-pagina-inicial-por-permissao.md)). Papéis adicionais podem ser criados na tela *Papéis e permissões*.

## Proteção da API

| Controle | Configuração |
|---|---|
| Cabeçalhos HTTP | **Helmet** (CSP desativada por ser uma API que só responde JSON) |
| CORS | Somente as origens listadas em `CORS_ORIGIN`; requisições de outras origens recebem 403. Métodos e cabeçalhos explicitamente permitidos. Credenciais habilitadas (`credentials: true`) para o cookie do refresh token. |
| Rate limiting | Global: 600 requisições / 15 min por IP. Login: 5 tentativas / 15 min. Troca de senha: 5 / hora (evita força bruta da senha atual com um token roubado). Atrás do Caddy, `TRUST_PROXY=1` faz o limite usar o IP real do cliente; o valor é um número de saltos, e não `true`, para que um `X-Forwarded-For` forjado não burle o limite. |
| Validação de entrada | **Zod** em todos os controllers (tipos, tamanhos, enums, UUIDs, datas). Erros retornam 422. |
| Sanitização | `trim` e normalização (e-mail em minúsculas, documento sem pontuação), limite de tamanho por campo |
| Injeção SQL | Prisma com consultas parametrizadas; a única consulta SQL manual (relatório de equipes) usa `Prisma.sql` parametrizado |
| CSV injection | Células iniciadas por `=`, `+`, `-`, `@`, tab ou CR recebem `'` na exportação |
| Tratamento de erros | `errorHandler` centralizado: erros de domínio viram respostas 4xx; erros inesperados retornam 500 genérico, sem stack trace, e são logados com o `requestId` |
| Segredos | Somente em variáveis de ambiente. `.env` fora do controle de versão; `.env.example` com valores fictícios. Em produção, vêm dos secrets do GitHub e o `.env` é gerado no próprio job de deploy |
| Usuário inicial | O seed lê a senha do administrador de `ADMIN_INITIAL_PASSWORD` (mínimo 8 caracteres) e só a define na criação, nunca sobrescrevendo uma senha já trocada |
| Contêineres | Backend roda com usuário sem privilégios (`app`) em imagem `node:24-alpine` multi-stage, sem dependências de desenvolvimento |
| Métricas | `/api/v1/metrics` responde 404 na borda (Caddy); o Prometheus coleta pela rede interna. O smoke test do deploy falha se a rota ficar exposta |
| HTTPS e cabeçalhos de borda | Certificado Let's Encrypt renovado automaticamente pelo Caddy, `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, cabeçalho `Server` removido |
| Rede de produção | Apenas as portas 80 e 443 abertas no NSG da Azure. A porta 22 fica fechada; MySQL, backend, Prometheus e frontend não publicam portas no host |
| Pipeline | Login na Azure por OIDC com identidade gerenciada (sem senha armazenada) e papel restrito ao resource group; acesso ao registro de imagens com o token temporário do próprio job |

### Relação com o OWASP Top 10 (2021)

| Risco | Mitigação |
|---|---|
| A01 Quebra de controle de acesso | RBAC por permissão em todas as rotas, entidades protegidas, papel protegido fora do cadastro, travas da própria conta, testes de permissão por rota |
| A02 Falhas criptográficas | bcrypt, hash de tokens, JWT assinado, HTTPS com HSTS em produção |
| A03 Injeção | Prisma parametrizado, Zod, proteção contra CSV injection |
| A04 Design inseguro | Regras de negócio no backend, transições de estado validadas no domínio, ADRs |
| A05 Configuração incorreta | Helmet, CORS restrito, segredos por variável de ambiente, contêiner sem root, portas fechadas, métricas bloqueadas na borda |
| A07 Falhas de identificação e autenticação | Rate limit de login e de troca de senha, rotação de refresh token em cookie httpOnly, senha temporária com validade e troca obrigatória, revogação de sessões |
| A09 Falhas de log e monitoramento | Logs estruturados, auditoria de negócio, métricas e dashboard |

## LGPD (Lei nº 13.709/2018)

### Dados pessoais tratados

| Titular | Dados | Finalidade |
|---|---|---|
| Usuários do sistema | Nome, e-mail, hash da senha, IP de criação da sessão | Autenticação, controle de acesso e auditoria |
| Clientes do buffet | Nome, CPF ou CNPJ, e-mail, telefone, observações | Identificar o contratante do evento e permitir contato |
| Colaboradores | Nome, telefone, cargo | Montagem de equipes e contato operacional |
| Comentários de tarefa | Texto livre, autor e data | Registro de observações da execução |

Não são tratados dados sensíveis (art. 5º, II), como saúde, origem racial ou biometria. Observações de evento e comentários de tarefa (por exemplo, "menu sem lactose") devem ser registrados sem identificar pessoas.

### Medidas adotadas

- **Minimização (art. 6º, III):** campos opcionais para documento, e-mail e telefone; a resposta de evento não expõe o documento do cliente; a auditoria de clientes grava apenas os **nomes** dos campos alterados, nunca documento, e-mail ou telefone; o histórico do evento não expõe o campo interno `changes`.
- **Segurança (art. 46):** autenticação, RBAC, hashes, validação de entrada, rate limiting e cabeçalhos de segurança descritos acima.
- **Cópias de dados pessoais:** a replicação de eventos não duplica o cadastro do cliente, apenas reaproveita o vínculo; o evento de origem registra `EVENT_USED_AS_TEMPLATE`.
- **Prevenção e rastreabilidade (art. 6º, VIII e X):** trilha de auditoria de todas as operações relevantes, incluindo cada exportação de relatório (`REPORT_EXPORTED`, com tipo, formato, filtros e quantidade de linhas).
- **Controle de acesso aos dados:** relatórios e exportações restritos à permissão `reports:view`, concedida ao `admin` e ao `gestor`. O colaborador não acessa clientes, relatórios nem a auditoria.
- **Não armazenamento em cache:** exportações respondem com `Cache-Control: no-store`.

### Pendências conhecidas

- **Eliminação a pedido do titular (art. 18, VI):** a exclusão é lógica para preservar o histórico operacional. Falta um procedimento de anonimização definitiva dos dados pessoais de um cliente ou colaborador quando solicitado.
- **Política de retenção:** ainda não há prazo definido para expurgo de `audit_logs` e `refresh_tokens` expirados. Os backups diários do banco de produção têm retenção de 7 dias.
- **Termo de privacidade:** a interface ainda não exibe aviso de privacidade aos usuários.
