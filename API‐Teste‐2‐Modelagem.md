# Modelagem — Teste de API 2: Aceitar Convite

## Endpoint

`POST /convites/:token/aceitar`

---

## Técnica: Tabela de Decisão

### Condições analisadas

| Condição | Descrição |
|----------|-----------|
| C1 | Usuário autenticado (token JWT válido) |
| C2 | Token de convite existe no banco |
| C3 | Status do convite é `pendente` |
| C4 | Usuário ainda não é membro do grupo |

### Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|------------------|------|------|------|------|------|
| C1 — Autenticado | N | S | S | S | S |
| C2 — Token existe | — | N | S | S | S |
| C3 — Status pendente | — | — | N | S | S |
| C4 — Não é membro | — | — | — | N | S |
| **Resultado esperado** | **401** | **404** | **400** | **409** | **200** |

---

## Casos de Teste Derivados

### CT01 — Sem autenticação

**Headers:** *(sem Authorization)*

**Resultado esperado:** `401 Unauthorized`
```json
{ "error": "Token não fornecido ou mal formatado." }
```

---

### CT02 — Token de convite inexistente

**Headers:** `Authorization: Bearer <token_valido>`

**URL:** `POST /convites/token-que-nao-existe/aceitar`

**Resultado esperado:** `404 Not Found`
```json
{ "error": "Convite não encontrado." }
```

---

### CT03 — Convite não está mais pendente (expirado ou já respondido)

**Headers:** `Authorization: Bearer <token_valido>`

**URL:** `POST /convites/<token_expirado_ou_aceito>/aceitar`

**Resultado esperado:** `400 Bad Request`
```json
{ "error": "Este convite não está mais pendente (Status: expirado)." }
```

---

### CT04 — Usuário já é membro do grupo

**Headers:** `Authorization: Bearer <token_valido>`

**URL:** `POST /convites/<token_valido>/aceitar`

*(Usuário já pertence ao grupo referenciado pelo convite)*

**Resultado esperado:** `409 Conflict`
```json
{ "error": "Você já é membro deste grupo." }
```

---

### CT05 — Aceite bem-sucedido

**Headers:** `Authorization: Bearer <token_valido>`

**URL:** `POST /convites/<token_pendente_valido>/aceitar`

**Resultado esperado:** `200 OK`
```json
{ "message": "Convite aceito com sucesso. Você agora faz parte do grupo!" }
```
