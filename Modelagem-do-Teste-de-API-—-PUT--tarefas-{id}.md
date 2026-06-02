**Técnica:** Tabela de Decisão

## Contexto

O endpoint `PUT /tarefas/{id}` permite editar uma tarefa existente no sistema VôLembrar. De acordo com a **RN08**, apenas o **criador da tarefa** ou um **administrador do grupo** pode editá-la. Usuários sem permissão devem receber erro 403.

## Condições de Entrada

| Condição | Sim (S) | Não (N) |
|---|---|---|
| C1: Token JWT válido e presente | S | N |
| C2: Tarefa existe (ID válido) | S | N |
| C3: Usuário é criador ou admin do grupo | S | N |
| C4: Corpo da requisição contém campo obrigatório (`titulo`) | S | N |

## Tabela de Decisão

| CT | C1 | C2 | C3 | C4 | Resultado Esperado |
|---|---|---|---|---|---|
| CT01 | S | S | S | S | 200 OK — tarefa atualizada com sucesso |
| CT02 | N | S | S | S | 401 Unauthorized — token ausente/inválido |
| CT03 | S | N | S | S | 404 Not Found — tarefa não existe |
| CT04 | S | S | N | S | 403 Forbidden — sem permissão (RN08) |
| CT05 | S | S | S | N | 422 Unprocessable Entity — campo `titulo` obrigatório ausente |

## Casos de Teste Derivados

### CT01 — Atualização com todos os dados válidos

**Pré-condição:** Token JWT válido, tarefa com ID existente, usuário é o criador

```json
PUT /tarefas/12
Authorization: Bearer <token_criador>

{
  "titulo": "Dar remédio às 14h",
  "descricao": "Losartana 50mg",
  "dataHora": "2025-06-10T14:00:00",
  "recorrencia": "diaria"
}
```

**Resultado esperado:** `200 OK` com corpo contendo a tarefa atualizada

---

### CT02 — Requisição sem token de autenticação

**Pré-condição:** Header `Authorization` ausente

```json
PUT /tarefas/12
(sem Authorization)

{
  "titulo": "Dar remédio às 14h"
}
```

**Resultado esperado:** `401 Unauthorized`

---

### CT03 — ID de tarefa inexistente

**Pré-condição:** Token válido, ID informado não existe no banco

```json
PUT /tarefas/99999
Authorization: Bearer <token_criador>

{
  "titulo": "Dar remédio às 14h"
}
```

**Resultado esperado:** `404 Not Found`

---

### CT04 — Usuário sem permissão tenta editar (RN08)

**Pré-condição:** Token de membro comum que não é o criador da tarefa

```json
PUT /tarefas/12
Authorization: Bearer <token_membro_sem_permissao>

{
  "titulo": "Dar remédio às 14h"
}
```

**Resultado esperado:** `403 Forbidden`

---

### CT05 — Campo obrigatório `titulo` ausente

**Pré-condição:** Token válido, tarefa existente, usuário com permissão

```json
PUT /tarefas/12
Authorization: Bearer <token_criador>

{
  "descricao": "Losartana 50mg"
}
```

**Resultado esperado:** `422 Unprocessable Entity` com mensagem de validação

## Critério de Aprovação

- **CT01:** Resposta 200 com corpo contendo tarefa atualizada e campo `atualizadoEm`
- **CT02:** Resposta 401
- **CT03:** Resposta 404
- **CT04:** Resposta 403 — validação da RN08
- **CT05:** Resposta 422 ou 400 com mensagem de erro sobre o campo `titulo`

## Regras de Negócio Cobertas

- **RN08:** Apenas o criador da tarefa ou administrador do grupo pode editar ou excluir tarefas.
