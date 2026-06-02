# Documentação da API — Enviar Convite

## Endpoint

`POST /grupos/:grupoId/convites`

---

## Descrição

Gera um convite com token único para que um familiar seja adicionado ao grupo de cuidado. O convite expira em **7 dias**. Somente membros do grupo podem gerar convites.

---

## Requisição

### URL Parameters

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `grupoId` | `string (UUID)` | ID do grupo familiar ao qual o convite pertence |

### Headers

| Key | Value |
|-----|-------|
| `Content-Type` | `application/json` |
| `Authorization` | `Bearer <jwt_token>` |

### Body

```json
{
  "email_convidado": "string"
}
```

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `email_convidado` | `string` | Sim | E-mail do familiar a ser convidado |

---

## Respostas

### 201 — Convite gerado com sucesso

```json
{
  "message": "Convite gerado com sucesso.",
  "token": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

### 400 — E-mail não informado

```json
{
  "error": "E-mail do convidado obrigatório."
}
```

### 401 — Token não fornecido ou inválido

```json
{
  "error": "Token não fornecido ou mal formatado."
}
```

```json
{
  "error": "Token inválido ou expirado."
}
```

### 403 — Usuário não é membro do grupo

```json
{
  "error": "Acesso negado. Você não é membro deste grupo."
}
```

### 500 — Erro interno

```json
{
  "error": "Erro ao gerar convite."
}
```

---

## Notas

- O `token` retornado é um UUID v4 e é utilizado nas rotas `/convites/:token/aceitar` e `/convites/:token/recusar`.
- O convite é armazenado com `status: "pendente"` e expira automaticamente após 7 dias.
- Convites expirados anteriores são marcados automaticamente no momento em que um novo convite é criado.
