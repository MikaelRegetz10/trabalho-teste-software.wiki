# Modelagem — Teste de API 1: Enviar Convite

## Endpoint

`POST /grupos/:grupoId/convites`

---

## Técnica: Particionamento de Equivalência

### Campo analisado: `email_convidado` (body) e condições de autenticação/autorização

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | E-mail ausente | Body enviado sem o campo `email_convidado` | 400 — E-mail do convidado obrigatório |
| P2 | Token JWT ausente | Requisição sem header `Authorization` | 401 — Token não fornecido ou mal formatado |
| P3 | Usuário não membro do grupo | Token válido, mas `grupoId` não pertence ao usuário | 403 — Acesso negado. Você não é membro deste grupo |
| P4 | Dados válidos | Token JWT válido, usuário membro do grupo, e-mail fornecido | 201 — Convite gerado com sucesso |

---

## Casos de Teste Derivados

### CT01 — Partição P1: E-mail ausente

**Request Body:**
```json
{}
```

**Resultado esperado:** `400 Bad Request`
```json
{ "error": "E-mail do convidado obrigatório." }
```

---

### CT02 — Partição P2: Sem autenticação

**Headers:** *(sem Authorization)*

**Request Body:**
```json
{ "email_convidado": "familiar@email.com" }
```

**Resultado esperado:** `401 Unauthorized`
```json
{ "error": "Token não fornecido ou mal formatado." }
```

---

### CT03 — Partição P3: Usuário não membro do grupo

**Headers:** `Authorization: Bearer <token_valido>`

**URL:** `POST /grupos/<grupoId_de_outro_usuario>/convites`

**Request Body:**
```json
{ "email_convidado": "familiar@email.com" }
```

**Resultado esperado:** `403 Forbidden`
```json
{ "error": "Acesso negado. Você não é membro deste grupo." }
```

---

### CT04 — Partição P4: Dados válidos

**Headers:** `Authorization: Bearer <token_valido>`

**Request Body:**
```json
{ "email_convidado": "familiar@email.com" }
```

**Resultado esperado:** `201 Created`
```json
{
  "message": "Convite gerado com sucesso.",
  "token": "<uuid>"
}