# Design System

A interface usa uma identidade visual própria, sem biblioteca de componentes de terceiros. As cores e medidas são definidas como **tokens CSS** em [`apps/frontend/src/index.css`](https://github.com/eduardaramalho/buffet-management-system/blob/main/apps/frontend/src/index.css) e consumidas pelos estilos em `App.css`, o que mantém a consistência entre as telas e facilita ajustes globais.

## Cores

| Papel | Token | Valor |
|---|---|---|
| Barra lateral e títulos | `--navy-950` / `--navy-900` | `#091a3a` / `#102650` |
| Ação primária, links | `--blue-600` | `#0d56bd` |
| Destaque (marca, alertas suaves) | `--gold-500` | `#e5a72d` |
| Fundo da aplicação | `--paper-100` | `#f5efe3` |
| Fundo de conteúdo | `--content-bg` | `#f7f9fc` |
| Texto principal | `--ink-900` | `#14213d` |
| Texto secundário | `--slate-600` | `#5d6b84` |
| Bordas | `--line-200` | `#dce2eb` |
| Sucesso | `--success-700` / `--success-100` | `#278243` / `#e8f7ec` |
| Erro | `--danger-700` / `--danger-100` | `#c24c43` / `#fff0ed` |
| Informativo | `--purple-700` / `--purple-100` | `#7049b8` / `#f0eafe` |
| Notificação | `--notification` | `#e0504d` |

A paleta combina azul-marinho para a estrutura e as ações com dourado para destaques da marca.

## Tipografia

| Uso | Fonte | Pesos |
|---|---|---|
| Texto corrido, formulários, tabelas | **DM Sans** | 400, 500, 600, 700 |
| Títulos, números de indicadores | **Manrope** | 500, 600, 700, 800 |

Ambas carregadas do Google Fonts.

## Componentes

| Componente | Arquivo | Uso |
|---|---|---|
| `Button` | `components/Button.tsx` | Ações primárias e secundárias |
| `Badge` | `components/Badge.tsx` | Status de eventos, tarefas, equipes e usuários, com tons padronizados |
| `Table` e `Pagination` | `components/Table.tsx`, `components/Pagination.tsx` | Listagens |
| `FormField` | `components/FormField.tsx` | Campo de formulário envolvido pelo próprio rótulo |
| `StatCard` | `components/StatCard.tsx` | Indicadores do dashboard |
| `BarChart` | `components/BarChart.tsx` | Gráficos dos relatórios em HTML/CSS acessível (`figure` com lista de valores) |
| `Notice` | `components/Notice.tsx` | Mensagens de sucesso, erro e aviso |
| `RefreshIndicator` | `components/RefreshIndicator.tsx` | "Atualizado há X s" e botão "Atualizar agora" |
| `Avatar`, `Logo`, `Icon` | `components/*.tsx` | Identidade e ícones SVG próprios |
| `InternalLayout` | `components/InternalLayout.tsx` | Barra lateral filtrada por permissão, breadcrumb e usuário logado; o botão Sair permanece acessível em telas baixas e no celular |
| `AuthLayout` | `components/AuthLayout.tsx` | Layout das telas de acesso (login e troca obrigatória): painel lateral navy e formulário à direita |
| `PasswordField` | `components/PasswordField.tsx` | Campo de senha com mostrar/ocultar e aviso de Caps Lock |
| `ResetPasswordDialog` | `components/ResetPasswordDialog.tsx` | Exibe uma única vez a senha temporária gerada pelo administrador |
| `RouteErrorBoundary` | `components/RouteErrorBoundary.tsx` | Contém erros de renderização de uma página sem derrubar o layout |
| `ReplicateEventDialog` | `components/ReplicateEventDialog.tsx` | Painel lateral em dois passos (dados e revisão) da replicação de eventos |
| Formulários de domínio | `ClientForm`, `EventForm`, `ServiceForm`, `TeamForm`, `CollaboratorForm`, `RuleForm`, `TaskForm`, `UserForm` | Cadastro e edição em modal ou painel lateral |

## Padrões de interface

- **Feedback em toda ação:** estados de carregamento, mensagens de sucesso e erro, e confirmação antes de ações destrutivas.
- **Permissões refletidas na interface:** itens de menu e botões (Novo, Editar, Excluir) aparecem apenas para quem tem a permissão, e cada usuário abre na primeira tela permitida; ações bloqueadas (como editar um administrador) ficam desabilitadas com explicação no `title`.
- **Atualização silenciosa:** o polling não mostra spinner nem perde filtros, foco ou formulários abertos.
- **Responsividade:** pontos de quebra em 1100 px, 900 px e 700 px; largura mínima de 320 px.
- **Acessibilidade:** botões de ícone com `aria-label`, gráficos com alternativa textual, rótulos envolvendo os campos de formulário.
