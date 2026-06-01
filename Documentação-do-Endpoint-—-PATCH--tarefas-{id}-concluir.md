# Documentação do Endpoint — Conclusão de Tarefa

## Endpoint
`PATCH /tarefas/{id}/concluir`

## Descrição
Marca uma tarefa como concluída, registrando o usuário responsável e o timestamp da ação (RF3). Apenas membros autenticados do grupo familiar ao qual a tarefa pertence podem realizar esta operação (RNF2).

## Requisição

### Path Parameter
| Parâmetro | Tipo   | Descrição                   |
|-----------|--------|-----------------------------|
| id        | string | Identificador único da tarefa|

### Headers
| Key           | Value                  |
|---------------|------------------------|
| Content-Type  | application/json       |
| Authorization | Bearer {token_jwt}     |

### Body
Sem body necessário.

---

## Respostas

### 200 — Tarefa marcada como concluída
```json
{
  "status": "sucesso",
  "mensagem": "Tarefa marcada como concluída",
  "dados": {
    "idTarefa": "tarefa01",
    "status": "CONCLUIDA",
    "concluidaPor": "abc123",
    "dataConclusao": "2026-06-01T14:00:00Z"
  }
}
```

### 401 — Não autorizado
```json
{
  "status": "erro",
  "mensagem": "Não autorizado",
  "codigoErro": "NAO_AUTORIZADO",
  "timestamp": "2026-06-01T14:00:00Z"
}
```

### 403 — Acesso negado
```json
{
  "status": "erro",
  "mensagem": "Acesso negado",
  "codigoErro": "ACESSO_NEGADO",
  "timestamp": "2026-06-01T14:00:00Z"
}
```

### 404 — Tarefa não encontrada
```json
{
  "status": "erro",
  "mensagem": "Tarefa não encontrada",
  "codigoErro": "TAREFA_NAO_ENCONTRADA",
  "timestamp": "2026-06-01T14:00:00Z"
}
```

### 409 — Tarefa já foi concluída
```json
{
  "status": "erro",
  "mensagem": "Tarefa já foi concluída",
  "codigoErro": "TAREFA_JA_CONCLUIDA",
  "timestamp": "2026-06-01T14:00:00Z"
}
```
