# Qualidade e Testes

## Estratégia

O desenvolvimento segue **TDD** (ciclo vermelho, verde, refatorar): para cada regra de negócio, o teste é escrito antes da implementação. Testes adicionados depois para código que já existia são registrados como **testes de caracterização**, e não como TDD ([ADR 0007](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0007-politica-de-qualidade-e-cobertura.md)). A pirâmide de testes do projeto tem três níveis:

```mermaid
flowchart TB
    e2e["<b>E2E</b> · Playwright<br/>1 jornada com 23 passos"]
    int["<b>Integração HTTP</b> · Jest + Supertest<br/>rotas, middlewares, permissões e erros"]
    unit["<b>Unitários</b> · Jest (backend) e Vitest + Testing Library (frontend)<br/>serviços, regras de domínio, funções puras, componentes e páginas"]
    e2e --- int --- unit

    style e2e fill:#f0eafe,stroke:#7049b8,color:#14213d
    style int fill:#e8f0ff,stroke:#0d56bd,color:#14213d
    style unit fill:#e8f7ec,stroke:#278243,color:#14213d
```

| Nível | Ferramentas | Onde | O que cobre |
|---|---|---|---|
| Unitário (backend) | Jest, ts-jest | `apps/backend/src/**/*.spec.ts` | Services com repositórios falsos, motor de regras, validação de CPF/CNPJ, métricas de relatório, exportadores CSV/PDF |
| Integração HTTP | Jest, Supertest | `apps/backend/src/**/*.spec.ts` | Rotas Express com middlewares reais: autenticação, permissões por rota, rate limit, CORS, mapeamento de erros |
| Unitário (frontend) | Vitest, Testing Library, jsdom | `apps/frontend/src/**/*.test.ts(x)` | Componentes, páginas, hooks (`usePolling` com fake timers, `useInitialLoad`, `useFormValidation`), schemas de validação, máscaras, regras do quadro de tarefas, interceptor do Axios e contrato dos endpoints |
| E2E | Playwright (Chromium) | `apps/e2e/tests` | Jornada completa do evento em navegador real contra backend e MySQL dedicados |

Os testes de backend não usam o banco de desenvolvimento: dependem de fakes e mocks injetados pelo construtor, o que os torna rápidos e determinísticos.

## Resultados

Medição feita em 27/11/2026 sobre o commit `bbf473f` da `main` (a mesma da tabela do README).

| Suíte | Testes | Linhas | Statements | Branches | Funções |
|---|---|---|---|---|---|
| Backend | 758 testes em 82 suítes | **98,68%** | 97,61% | 93,50% | 95,57% |
| Frontend | 564 testes em 60 arquivos | **97,13%** | 92,63% | 90,35% | 89,40% |
| E2E | 23 passos encadeados | não se aplica | | | |

| Exigência | Mínimo do Portfólio | Threshold do CI | Situação |
|---|---|---|---|
| Cobertura do backend | 75% | 85% em linhas, statements, branches e funções (`jest.config.cjs`) | ✅ |
| Cobertura do frontend | 25% | 80% em linhas, statements, branches e funções, medido sobre todo o `src/` (`vitest.config.ts`) | ✅ |

### Política de cobertura

Definida no [ADR 0007](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0007-politica-de-qualidade-e-cobertura.md):

- **Uma única lista de exclusões**, idêntica no Jest, no Vitest e no Sonar: apenas código gerado, testes e os pontos de entrada que só montam a aplicação (`server.ts`, `seed.ts`, `main.tsx`, `App.tsx`). Rotas e factories são cobertas pelos testes de permissão.
- **Quatro métricas exigidas**, porque a métrica de linhas sozinha é enganosa em componentes escritos em poucas linhas.
- **Garantia em duas camadas:** os thresholds reprovam o job de cada aplicação, e cada job publica a tabela de cobertura no resumo do GitHub Actions; o Quality Gate do Sonar reprova o job `sonar` para o código novo.
- **Triagem de issues do Sonar:** High e Medium sempre corrigidas; Low corrigidas quando barato ou aceitas com justificativa; falso positivo só com justificativa técnica.

## Jornada E2E

A suíte [`jornada-evento.spec.ts`](https://github.com/eduardaramalho/buffet-management-system/blob/main/apps/e2e/tests/jornada-evento.spec.ts) executa, em sequência e no navegador:

1. Login do administrador
2. Cadastro de usuário com papel de gestor
3. Cadastro de cliente
4. Catálogo de serviços: cadastro, nome duplicado recusado e "Outro" protegido
5. Cadastro de equipe com novo colaborador
6. Cadastros de apoio: colaboradores, inativação de equipe e papéis
7. Criação de regra no motor de regras
8. Criação do evento e vínculo da equipe
9. Fluxo alternativo: conflito de agenda da equipe e cancelamento de evento
10. Exclusão e restauração de um evento
11. Confirmação do evento: regras aplicadas, tarefas geradas e atribuídas à equipe
12. Tarefa manual e tarefas da regra já atribuídas
13. Execução: evento iniciado e tarefas concluídas
14. Conclusão do evento
15. Replicação do evento concluído como base de um novo evento
16. Dashboard gerencial
17. Relatórios gerenciais e exportações
18. Redefinição de senha: o administrador gera uma senha temporária
19. Troca obrigatória: a gestora entra com a senha temporária e define uma nova
20. Controle de acesso: o gestor opera o sistema, sem gerir papéis nem a própria conta (inclui a recusa de troca de senha pela edição de usuário) ([ADR 0018](https://github.com/eduardaramalho/buffet-management-system/blob/main/docs/adr/0018-gestor-com-acesso-completo-e-admin-protegido.md))
21. Sessão: recarregar a página mantém o login na mesma tela, com o refresh token em cookie httpOnly (ADR 0020)
22. Sessão: o botão Sair continua acessível em tela baixa e no celular, e o F5 depois de sair não restaura a sessão
23. Colaborador acompanha eventos e move o status das tarefas, sem editar nada

Ao longo da jornada, as tarefas são movidas pelos botões *Mover para* do detalhe (a alternativa acessível ao arraste), o detalhe de uma tarefa Pendente não oferece Concluída, um comentário é registrado na execução e outro pelo colaborador e o dashboard mostra o card de tarefas atrasadas.

Qualquer erro de JavaScript não tratado na página faz o passo falhar, mesmo que a API tenha respondido corretamente. O relatório HTML com *trace* das falhas é publicado como artefato do CI.

## Análise estática

| Ferramenta | Configuração | Uso |
|---|---|---|
| **SonarCloud** | [`sonar-project.properties`](https://github.com/eduardaramalho/buffet-management-system/blob/main/sonar-project.properties), job `sonar` do CI | Bugs, code smells, vulnerabilidades, *security hotspots* e duplicação de `apps/backend/src` e `apps/frontend/src`, com a cobertura LCOV dos dois apps importada. O job aguarda o Quality Gate e falha se ele reprovar |
| **TypeScript** | `tsconfig.json` de cada app (`strict` no backend; `noUnusedLocals` e `noUnusedParameters` no frontend) | O job `backend` roda `npm run typecheck`, que confere também os testes, antes da suíte; o job `e2e` confere os tipos da suíte Playwright; os builds falham com erro de tipos |
| **ESLint** | `apps/frontend/eslint.config.js` | Regras de React Hooks e TypeScript no frontend. O job `frontend` roda `npm run lint` com `--max-warnings 0`: qualquer erro ou aviso reprova o pipeline |

Painel público do projeto: [sonarcloud.io/project/overview?id=eduardaramalho_buffet-management-system](https://sonarcloud.io/project/overview?id=eduardaramalho_buffet-management-system). Os badges de Quality Gate e cobertura ficam no README.

## Revisão de código e versionamento

- Desenvolvimento em módulos incrementais, um por vez, conforme o cronograma da RFC.
- Commits no padrão **Conventional Commits** (`feat(tasks): ...`, `fix(teams): ...`, `test(e2e): ...`, `docs: ...`), com escopo do módulo.
- Funcionalidades integradas à `main` só por **Pull Requests** ([PRs do repositório](https://github.com/eduardaramalho/buffet-management-system/pulls?q=is%3Apr)). A `main` é protegida por um ruleset versionado em [`.github/rulesets/main.json`](https://github.com/eduardaramalho/buffet-management-system/blob/main/.github/rulesets/main.json): sem push direto, sem force push e sem exclusão da branch, e todo merge exige os checks `backend`, `frontend`, `e2e` e `sonar` aprovados, com a branch atualizada.
- As tarefas do projeto são acompanhadas no Jira (espaço EventosPro, chave KAN), e cada branch e commit cita a tarefa correspondente.
- Cada decisão de arquitetura relevante é registrada em ADR antes ou junto da implementação ([Decisões Técnicas](Decisoes-Tecnicas)).

## Como rodar

Veja a seção [Testes](Como-Rodar#testes) da página Como Rodar.
