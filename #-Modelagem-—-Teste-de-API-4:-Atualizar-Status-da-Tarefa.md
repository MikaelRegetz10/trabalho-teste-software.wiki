## Endpoint

`PATCH /tarefas/:tarefaId/status`

---

## Técnica: Tabela de Decisão

### Condições analisadas

| Condição | Descrição |
|----------|-----------|
| C1 | Usuário autenticado (token JWT válido) |
| C2 | Tarefa existe e pertence ao grupo do usuário |
| C3 | Valor de `status` é válido (`concluida`, `cancelada` ou `pendente`) |

### Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|------------------|------|------|------|------|
| C1 — Autenticado | N | S | S | S |
| C2 — Tarefa existe no grupo | — | N | S | S |
| C3 — Status válido | — | — | N | S |
| **Resultado esperado** | **401** | **404** | **400** | **200** |

---

## Casos de Teste Derivados

### CT01 — Sem autenticação

**Headers:** *(sem Authorization)*

**Request Body:**
```json
{ "status": "concluida" }
```

**Resultado esperado:** `401 Unauthorized`
```json
{ "error": "Token não fornecido ou mal formatado." }
```

---

### CT02 — Tarefa não encontrada

**Headers:** `Authorization: Bearer <token_valido>`

**URL:** `PATCH /tarefas/tarefa-inexistente-000/status`

**Request Body:**
```json
{ "status": "concluida" }
```

**Resultado esperado:** `404 Not Found`
```json
{ "error": "Tarefa não encontrada." }
```

---

### CT03 — Status inválido

**Headers:** `Authorization: Bearer <token_valido>`

**Request Body:**
```json
{ "status": "em_andamento" }
```

**Resultado esperado:** `400 Bad Request`
```json
{ "error": "Status informado é inválido." }
```

---

### CT04 — Atualização bem-sucedida para "concluida"

**Headers:** `Authorization: Bearer <token_valido>`

**URL:** `PATCH /tarefas/{{tarefaId}}/status`

**Request Body:**
```json
{ "status": "concluida" }
```

**Resultado esperado:** `200 OK`
```json
{ "message": "Status alterado com sucesso para concluida." }
```
