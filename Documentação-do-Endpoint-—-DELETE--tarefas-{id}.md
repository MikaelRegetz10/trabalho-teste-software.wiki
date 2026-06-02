## Informações Gerais

| Campo | Valor |
|---|---|
| Método | `DELETE` |
| URL | `/tarefas/{id}` |
| Autenticação | Bearer Token (JWT) |
| Content-Type | Não necessário |
| Descrição | Remove permanentemente uma tarefa do sistema. Somente o criador da tarefa ou um administrador do grupo familiar pode realizar esta operação (RN08). |

## Parâmetros de Rota

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | integer | Sim | ID da tarefa a ser excluída |

## Cabeçalhos

```
Authorization: Bearer <token>
```

## Corpo da Requisição

Não há corpo — `DELETE` não requer body.

## Respostas

### 200 OK ou 204 No Content — Exclusão bem-sucedida

```json
{
  "mensagem": "Tarefa excluída com sucesso."
}
```

> Alguns sistemas retornam `204 No Content` sem corpo. Ambos os códigos são aceitos como resposta de sucesso.

### 401 Unauthorized — Token inválido ou ausente

```json
{
  "erro": "Token de autenticação inválido ou ausente."
}
```

### 403 Forbidden — Sem permissão (RN08)

```json
{
  "erro": "Apenas o criador da tarefa ou um administrador do grupo pode excluir esta tarefa."
}
```

### 404 Not Found — Tarefa inexistente

```json
{
  "erro": "Tarefa não encontrada."
}
```

## Regras de Negócio Aplicadas

| Regra | Descrição |
|---|---|
| **RN08** | Somente o criador da tarefa ou administrador do grupo pode excluir tarefas |
| **RN10** | A exclusão de uma tarefa deve ser refletida imediatamente na agenda de todos os membros do grupo familiar |
