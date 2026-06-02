**Técnica:** Particionamento de Equivalência

## Contexto

O endpoint `DELETE /tarefas/{id}` remove permanentemente uma tarefa do sistema VôLembrar. Conforme a **RN08**, apenas o **criador** da tarefa ou um **administrador do grupo** pode excluí-la. Usuários sem permissão devem receber erro 403.

## Partições de Equivalência

| Classe | Partição | Descrição |
|---|---|---|
| **Autenticação** | Válida | Token JWT presente e válido |
| | Inválida | Token ausente ou expirado |
| **ID da Tarefa** | Existente | ID corresponde a uma tarefa cadastrada no banco |
| | Inexistente | ID não existe no banco de dados |
| **Permissão (RN08)** | Autorizado | Usuário é o criador da tarefa ou admin do grupo |
| | Não autorizado | Usuário é membro comum, sem permissão de exclusão |

## Casos de Teste por Partição

| CT | Partições Combinadas | Entrada | Resultado Esperado |
|---|---|---|---|
| CT01 | Autenticação Válida / ID Existente / Autorizado (criador) | Token do criador, ID existente | 200 OK ou 204 No Content — tarefa excluída |
| CT02 | Autenticação Inválida / — / — | Sem token no header | 401 Unauthorized |
| CT03 | Autenticação Válida / ID Inexistente / — | Token OK, `id = 99999` | 404 Not Found |
| CT04 | Autenticação Válida / ID Existente / Não autorizado | Token de membro sem permissão | 403 Forbidden (RN08) |
| CT05 | Autenticação Válida / ID Existente / Autorizado (admin) | Token de admin do grupo | 200 OK ou 204 No Content — tarefa excluída |

## Casos de Teste Detalhados

### CT01 — Exclusão pelo criador da tarefa

**Pré-condição:** Token JWT válido do criador; tarefa com o ID informado existe

```
DELETE /tarefas/15
Authorization: Bearer <token_criador>
```

**Resultado esperado:** `200 OK` ou `204 No Content`

---

### CT02 — Requisição sem token de autenticação

**Pré-condição:** Header `Authorization` ausente

```
DELETE /tarefas/15
(sem Authorization)
```

**Resultado esperado:** `401 Unauthorized`

---

### CT03 — ID de tarefa inexistente

**Pré-condição:** Token válido; ID informado não corresponde a nenhuma tarefa

```
DELETE /tarefas/99999
Authorization: Bearer <token_criador>
```

**Resultado esperado:** `404 Not Found`

---

### CT04 — Membro sem permissão tenta excluir (RN08)

**Pré-condição:** Token de membro comum que não é o criador da tarefa

```
DELETE /tarefas/15
Authorization: Bearer <token_membro_sem_permissao>
```

**Resultado esperado:** `403 Forbidden`

---

### CT05 — Exclusão pelo administrador do grupo

**Pré-condição:** Token de usuário com perfil de administrador do grupo

```
DELETE /tarefas/15
Authorization: Bearer <token_admin>
```

**Resultado esperado:** `200 OK` ou `204 No Content`

## Critério de Aprovação

- **CT01 e CT05:** Status 200 ou 204 — tarefa removida com sucesso
- **CT02:** Status 401
- **CT03:** Status 404
- **CT04:** Status 403 com mensagem relacionada à RN08

## Regras de Negócio Cobertas

- **RN08:** Apenas o criador da tarefa ou administrador do grupo pode excluir tarefas.
