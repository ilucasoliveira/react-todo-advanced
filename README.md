# Todo React avançado · Context, hooks e memoization

Lista de tarefas em **React** que salva os dados no navegador. Foi feita para praticar **Context API**, **hooks customizados** e **memoization** (`useMemo`, `useCallback` e `React.memo`), com testes em **Vitest**.

Exercício do curso da EBAC sobre React avançado.

## Funcionalidades

- Adicionar tarefas de até 200 caracteres, sem aceitar texto só com espaços.
- Concluir, reabrir e remover tarefas.
- Filtrar por todas, pendentes e concluídas.
- Contadores e barra de progresso.
- Tarefas salvas no `localStorage`, que continuam após recarregar.
- Recuperação de dados inválidos e aviso quando o armazenamento falha.
- Tema escuro, layout mobile first e navegação por teclado.

## Decisões técnicas

- O `TodoProvider` guarda `todos` e `filter`. Os componentes acessam pelo hook `useTodos`.
- O texto do formulário fica em estado local, então digitar não atualiza o Context nem renderiza a lista.
- O hook `useLocalStorage` lê o valor salvo com validação de formato e persiste as mudanças com `useEffect`.

### Memoization

- `TodoList` usa `useMemo` para refazer o filtro só quando a lista ou o filtro mudam.
- `TodoStats` usa `useMemo` para contar as concluídas.
- `TodoItem` usa `React.memo` e recebe callbacks estáveis com `useCallback`.
- Ao concluir uma tarefa, só o objeto dela é trocado. As outras mantêm a referência e não renderizam de novo.

## Testes

Os testes cobrem adição, conclusão, reabertura, remoção, os três filtros, texto vazio, foco do formulário, persistência após remontar, dados inválidos e `localStorage` indisponível.

## Tecnologias

- React 19 e JavaScript
- Vite
- Vitest, Testing Library e jsdom
- CSS mobile first

## Como rodar

Requisitos: Node.js 22.12 ou superior e npm.

```bash
npm ci
npm run dev
```

Abra o endereço que o Vite mostrar (normalmente http://localhost:5173).

| Comando | O que faz |
|---|---|
| `npm test` | Roda os testes |
| `npm run build` | Gera a versão de produção em `dist/` |
| `npm run preview` | Serve a versão de produção localmente |

## Estrutura

```text
src/
  components/   # formulário, filtros, lista, item e estatísticas
  context/      # TodoContext, TodoProvider e useTodos
  hooks/        # useLocalStorage
  App.jsx
  main.jsx      # ponto de entrada com o Provider
tests/          # testes de comportamento
```

## Autor

Feito por **Lucas de Oliveira**, desenvolvedor back-end Python.

[ilucasoliveira.dev](https://ilucasoliveira.dev) · [LinkedIn](https://www.linkedin.com/in/ilucasoliveira/) · [GitHub](https://github.com/ilucasoliveira)
