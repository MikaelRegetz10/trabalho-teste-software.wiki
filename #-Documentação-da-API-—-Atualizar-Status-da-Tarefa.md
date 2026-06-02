## Endpoint

`PATCH /tarefas/:tarefaId/status`

---

## Descrição

Atualiza o status de uma tarefa existente. Os valores permitidos são `concluida`, `cancelada` e `pendente`. A alteração é registrada automaticamente no histórico da tarefa com a ação correspondente (`conclusao`, `cancelamento` ou `edicao`).

---

## Requisição

### URL Parameters

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `tarefaId` | `string (UUID)` | ID único da tarefa a ser atualizada |

### Headers

| Key | Value |
|-----|-------|
| `Authorization` | `Bearer <jwt_token>` |
| `Content-Type` | `application/json` |

### Body

```json
{
  "status": "string"
}
```

| Campo | Tipo | Obrigatório | Valores aceitos |
|-------|------|-------------|-----------------|
| `status` | `string` | Sim | `"concluida"`, `"cancelada"`, `"pendente"` |

---

## Respostas

### 200 — Status alterado com sucesso

```json
{ "message": "Status alterado com sucesso para concluida." }
```

> O valor na mensagem reflete o status informado na requisição.

### 400 — Status inválido

```json
{ "error": "Status informado é inválido." }
```

### 401 — Token JWT ausente ou inválido

```json
{ "error": "Token não fornecido ou mal formatado." }
```

```json
{ "error": "Token inválido ou expirado." }
```

### 404 — Tarefa não encontrada

```json
{ "error": "Tarefa não encontrada." }
```

### 500 — Erro interno

```json
{ "error": "Erro ao atualizar status." }
```

---

## Notas

- O sistema determina automaticamente o grupo da tarefa a partir do `tarefaId`, dispensando o `grupoId` na URL.
- A cada atualização, um registro é inserido na tabela `historico_tarefa` com o `acao` correspondente ao novo status.
- Qualquer membro do grupo pode alterar o status de uma tarefa; não há restrição de papel para essa operação.
