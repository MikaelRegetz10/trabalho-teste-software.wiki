# Documentação da API — Aceitar Convite

## Endpoint

`POST /convites/:token/aceitar`

---

## Descrição

Permite que um usuário autenticado aceite um convite para ingressar em um grupo familiar. Ao aceitar, o usuário é adicionado ao grupo com o papel de `cuidador` e o status do convite é atualizado para `aceito`.

---

## Requisição

### URL Parameters

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `token` | `string (UUID)` | Token único do convite, gerado em `POST /grupos/:grupoId/convites` |

### Headers

| Key | Value |
|-----|-------|
| `Authorization` | `Bearer <jwt_token>` |

### Body

Não requer body.

---

## Respostas

### 200 — Convite aceito com sucesso

```json
{
  "message": "Convite aceito com sucesso. Você agora faz parte do grupo!"
}
```

### 400 — Convite não está mais pendente

```json
{
  "error": "Este convite não está mais pendente (Status: expirado)."
}
```

> O valor de `Status` pode ser: `aceito`, `recusado` ou `expirado`.

### 401 — Token JWT ausente ou inválido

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

### 404 — Convite não encontrado

```json
{
  "error": "Convite não encontrado."
}
```

### 409 — Usuário já é membro do grupo

```json
{
  "error": "Você já é membro deste grupo."
}
```

### 500 — Erro interno

```json
{
  "error": "Erro ao aceitar convite."
}
```

---

## Notas

- Convites expirados são marcados automaticamente antes de cada tentativa de aceite.
- O papel atribuído ao novo membro é sempre `cuidador`.
- Após aceitar, o campo `respondido_em` do convite é atualizado com o timestamp atual.
