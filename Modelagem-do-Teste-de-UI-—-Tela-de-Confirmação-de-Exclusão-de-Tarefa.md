**Técnica:** Tabela de Decisão

## Contexto

Teste do fluxo de exclusão de tarefa via interface do VôLembrar. O usuário aciona o botão de excluir, um modal de confirmação é exibido, e a ação é concluída ou cancelada. O foco está na **RN08**, que determina que somente o criador da tarefa ou administrador do grupo pode excluí-la.

## Condições de Entrada

| Condição | Sim (S) | Não (N) |
|---|---|---|
| C1: Usuário tem permissão (criador ou admin do grupo) | S | N |
| C2: Usuário confirma a exclusão no modal | S | N |

## Tabela de Decisão

| CT | C1 | C2 | Resultado Esperado |
|---|---|---|---|
| CT01 | S | S | Tarefa excluída; removida da lista; mensagem de confirmação exibida |
| CT02 | S | N | Modal fechado; tarefa permanece na lista |
| CT03 | N | — | Botão de excluir não visível ou ação bloqueada (RN08) |
| CT04 | S (admin) | S | Tarefa excluída pelo admin; removida da lista; mensagem exibida |

## Casos de Teste Detalhados

### CT01 — Criador confirma a exclusão

**Pré-condição:** Usuário logado como criador da tarefa

| Passo | Ação | Resultado Esperado |
|---|---|---|
| 1 | Fazer login como criador | Menu principal visível |
| 2 | Navegar para `/tarefas` | Lista de tarefas carregada |
| 3 | Clicar no botão excluir da tarefa | Modal de confirmação exibido |
| 4 | Clicar em "Confirmar" no modal | Modal fecha; tarefa some da lista |
| 5 | Verificar lista | Tarefa não aparece mais; mensagem "Tarefa excluída com sucesso" exibida |

---

### CT02 — Criador cancela a exclusão

**Pré-condição:** Usuário logado como criador da tarefa

| Passo | Ação | Resultado Esperado |
|---|---|---|
| 1 | Fazer login como criador | Menu principal visível |
| 2 | Navegar para `/tarefas` | Lista de tarefas carregada |
| 3 | Clicar no botão excluir da tarefa | Modal de confirmação exibido |
| 4 | Clicar em "Cancelar" no modal | Modal fecha; tarefa permanece na lista |

---

### CT03 — Membro sem permissão (RN08)

**Pré-condição:** Usuário logado como membro comum (não é o criador da tarefa e não é admin)

| Passo | Ação | Resultado Esperado |
|---|---|---|
| 1 | Fazer login como membro | Menu principal visível |
| 2 | Navegar para `/tarefas` | Lista de tarefas carregada |
| 3 | Verificar presença do botão excluir | Botão `.btn-excluir` não está visível no DOM |

---

### CT04 — Admin do grupo exclui tarefa de outro membro

**Pré-condição:** Usuário logado com perfil de administrador do grupo

| Passo | Ação | Resultado Esperado |
|---|---|---|
| 1 | Fazer login como admin | Menu principal visível |
| 2 | Navegar para `/tarefas` | Lista de tarefas carregada |
| 3 | Clicar no botão excluir da tarefa | Modal de confirmação exibido |
| 4 | Clicar em "Confirmar" no modal | Modal fecha; tarefa some da lista |
| 5 | Verificar lista | Tarefa não aparece mais; mensagem "Tarefa excluída com sucesso" exibida |

## Critério de Aprovação

- **CT01 e CT04:** Tarefa desaparece da lista após confirmação; mensagem de sucesso exibida
- **CT02:** Tarefa permanece na lista após cancelamento do modal
- **CT03:** Elemento `.btn-excluir` não visível para o membro sem permissão

## Regras de Negócio Cobertas

| Regra | CT(s) |
|---|---|
| **RN08** — Apenas criador ou admin pode excluir tarefas | CT03, CT04 |
