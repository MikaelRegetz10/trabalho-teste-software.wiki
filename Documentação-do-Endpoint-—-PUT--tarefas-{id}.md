## Informações Gerais

| Campo | Valor |
|---|---|
| Método | `PUT` |
| URL | `/tarefas/{id}` |
| Autenticação | Bearer Token (JWT) |
| Content-Type | `application/json` |
| Descrição | Permite editar os dados de uma tarefa existente. Somente o criador da tarefa ou um administrador do grupo familiar pode realizar esta operação (RN08). |

## Parâmetros de Rota

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `id` | integer | Sim | ID da tarefa a ser atualizada |

## Cabeçalhos

```
Authorization: Bearer <token>
Content-Type: application/json
```

## Corpo da Requisição

```json
{
  "titulo": "string (obrigatório)",
  "descricao": "string (opcional)",
  "dataHora": "string ISO 8601 (opcional) — ex: 2025-06-10T14:00:00",
  "recorrencia": "string (opcional) — ex: diaria, semanal, mensal",
  "idosoId": "integer (opcional)"
}
```

### Campos

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `titulo` | string | **Sim** | Título da tarefa |
| `descricao` | string | Não | Descrição detalhada da tarefa |
| `dataHora` | string (ISO 8601) | Não | Data e hora de realização da tarefa |
| `recorrencia` | string | Não | Frequência de repetição: `diaria`, `semanal`, `mensal` |
| `idosoId` | integer | Não | ID do idoso vinculado à tarefa (RN06) |

## Respostas

### 200 OK — Atualização bem-sucedida

```json
{
  "id": 12,
  "titulo": "Dar remédio às 14h",
  "descricao": "Losartana 50mg",
  "dataHora": "2025-06-10T14:00:00",
  "recorrencia": "diaria",
  "status": "pendente",
  "criadoPor": 3,
  "idosoId": 1,
  "atualizadoEm": "2025-06-01T10:22:00"
}
```

### 401 Unauthorized — Token inválido ou ausente

```json
{
  "erro": "Token de autenticação inválido ou ausente."
}
```

### 403 Forbidden — Sem permissão (RN08)

```json
{
  "erro": "Apenas o criador da tarefa ou um administrador do grupo pode editar esta tarefa."
}
```

### 404 Not Found — Tarefa inexistente

```json
{
  "erro": "Tarefa não encontrada."
}
```

### 422 Unprocessable Entity — Validação de campos

```json
{
  "erro": "O campo 'titulo' é obrigatório."
}
```

## Regras de Negócio Aplicadas

| Regra | Descrição |
|---|---|
| **RN06** | Toda tarefa deve estar vinculada a um idoso cadastrado |
| **RN08** | Somente o criador da tarefa ou administrador do grupo pode editar tarefas |
| **RN10** | Qualquer alteração na agenda deve ser refletida imediatamente para todos os membros do grupo |
