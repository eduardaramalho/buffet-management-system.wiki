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
| `FormField` | `components/FormField.tsx` | Campo envolvido pelo próprio rótulo, usado só no login |
| `FormModal` | `components/form/FormModal.tsx` | Modal centralizado (`<dialog>` em portal) de todos os formulários de cadastro e edição, com seções, Cancelar e Salvar sempre à direita do rodapé, Esc, Tab preso e foco devolvido ([ADR 0016](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0016-padrao-de-formularios-em-modal.md)) |
| Campos de formulário | `components/form/` (`Field`, `TextField`, `TextAreaField`, `SelectField`, `MaskedField`, `MaskedInput`, `PasswordField`, `FieldError`, `FieldGroup`, `ChoiceCard`, `SegmentedControl`, `Switch`, `FormSection`) | Rótulo, marca de obrigatório, ajuda e erro em português abaixo do campo, ligado por `aria-describedby`; máscaras de telefone, CPF, CNPJ e números |
| `ConfirmDialog` | `components/ConfirmDialog.tsx` | Confirmação de ações que não podem ser desfeitas, como cancelar uma tarefa |
| `LoadBoundary` | `components/LoadBoundary.tsx` | Primeira carga de cada bloco: indicador só depois de 300 ms e *Tentar de novo* no erro ([ADR 0019](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0019-estado-de-carregamento-das-telas.md)) |
| Avisos (toast) | `contexts/ToastContext.tsx` | Aviso de sucesso ou erro em região `aria-live`, que some em 4 segundos |
| Quadro de tarefas | `components/tasks/` (`TaskColumn`, `TaskCard`, `TaskDetailDialog`, `TaskFilterMenu`) | Colunas com arrastar e soltar e rolagem própria, card com prazo e destaque de atraso, detalhe em modal com *Mover para* e comentários, filtros de equipe e evento no menu de três pontos ([ADR 0017](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0017-quadro-de-tarefas-arraste-e-comentarios.md)) |
| `StatCard` | `components/StatCard.tsx` | Indicadores do dashboard |
| `BarChart` | `components/BarChart.tsx` | Gráficos dos relatórios em HTML/CSS acessível (`figure` com lista de valores) |
| `Notice` | `components/Notice.tsx` | Mensagens de sucesso, erro e aviso |
| `RefreshIndicator` | `components/RefreshIndicator.tsx` | "Atualizado há X s" e botão "Atualizar agora" |
| `Avatar`, `Logo`, `Icon` | `components/*.tsx` | Identidade e ícones SVG próprios. Os favicons (`public/favicon.svg`, `favicon.ico` e `apple-touch-icon.png`) usam o mesmo logo |
| `InternalLayout` | `components/InternalLayout.tsx` | Barra lateral por seções, filtrada por permissão, que pode ser recolhida para só ícones (a escolha fica salva no navegador); contagem de tarefas sem equipe no item Tarefas; breadcrumb e usuário logado; o botão Sair permanece acessível em telas baixas e no celular |
| `AuthLayout` | `components/AuthLayout.tsx` | Layout das telas de acesso (login e troca obrigatória): painel navy com o logo centralizado e formulário à direita |
| `PasswordField` | `components/PasswordField.tsx` | Campo de senha com mostrar/ocultar e aviso de Caps Lock |
| `ResetPasswordDialog` | `components/ResetPasswordDialog.tsx` | Painel lateral que confirma a redefinição e exibe uma única vez a senha temporária |
| `RouteErrorBoundary` | `components/RouteErrorBoundary.tsx` | Contém erros de renderização de uma página sem derrubar o layout |
| `ReplicateEventDialog` | `components/ReplicateEventDialog.tsx` | Painel lateral em dois passos (dados e revisão) da replicação de eventos |
| Formulários de domínio | `ClientForm`, `EventForm`, `ServiceForm`, `TeamForm`, `CollaboratorForm`, `RuleForm`, `TaskForm`, `UserForm`, `RoleForm` | Cadastro e edição no `FormModal`; Evento, Equipe e Regra divididos em seções. Cada um tem um schema em `validation/` com os mesmos limites da API |

## Padrões de interface

- **Feedback em toda ação:** Salvar desabilitado com "Salvando..." durante o envio, aviso de sucesso, erro da API dentro do próprio modal e confirmação antes de ações destrutivas.
- **Primeira carga sem dados falsos:** a tela não mostra "0 eventos" nem lista vazia antes da resposta; o cabeçalho aparece na hora e os dados entram quando chegam.
- **Listas longas:** nas listagens, a tabela rola dentro do próprio card com o cabeçalho das colunas fixo, e cada coluna do quadro de tarefas rola por dentro. Em celular e em telas baixas, a página volta a rolar inteira.
- **Título da aba:** cada tela define o título no formato "Tela · EventosPro" (`usePageTitle`).
- **Permissões refletidas na interface:** itens de menu e botões (Novo, Editar, Excluir) aparecem apenas para quem tem a permissão, e cada usuário abre na primeira tela permitida; ações bloqueadas (como editar um administrador) ficam desabilitadas com explicação no `title`.
- **Atualização silenciosa:** o polling não mostra spinner nem perde filtros, foco ou formulários abertos.
- **Responsividade:** pontos de quebra em 900 px, 760 px e 700 px, ajuste para telas com até 720 px de altura e largura mínima de 320 px. Animações respeitam `prefers-reduced-motion`.
- **Acessibilidade:** botões de ícone com `aria-label`, gráficos com alternativa textual, campos com rótulo, `aria-required` e erro ligado ao controle, modais com foco preso e devolvido, e alternativa por botões ao arrastar e soltar (WCAG 2.5.7).
