## Endpoint

`POST /grupos/:grupoId/tarefas`

---

## Descrição

Cria uma nova tarefa vinculada a um grupo familiar. A tarefa é registrada com status `pendente` e uma notificação é agendada automaticamente com base na antecedência mínima informada. Somente membros do grupo podem criar tarefas.

---

## Requisição

### URL Parameters

| Parâmetro | Tipo | Descrição |
|-----------|------|-----------|
| `grupoId` | `string (UUID)` | ID do grupo familiar ao qual a tarefa pertence |

### Headers

| Key | Value |
|-----|-------|
| `Content-Type` | `application/json` |
| `Authorization` | `Bearer <jwt_token>` |

### Body

```json
{
  "idoso_id": "string",
  "responsavel_id": "string",
  "titulo": "string",
  "descricao": "string",
  "data_hora_execucao": "YYYY-MM-DDTHH:mm:ssZ",
  "e_critica": false,
  "antecedencia_min": 30
}
```

| Campo | Tipo | Obrigatório | Descrição |
|-------|------|-------------|-----------|
| `idoso_id` | `string (UUID)` | Sim | ID do idoso ao qual a tarefa se refere |
| `responsavel_id` | `string (UUID)` | Sim | ID do usuário responsável pela execução da tarefa |
| `titulo` | `string` | Sim | Título descritivo da tarefa |
| `descricao` | `string` | Não | Detalhamento adicional da tarefa |
| `data_hora_execucao` | `string (ISO 8601)` | Sim | Data e hora programada para a execução |
| `e_critica` | `boolean` | Não | Indica se a tarefa é crítica (padrão: `false`) |
| `antecedencia_min` | `integer` | Sim | Minutos de antecedência para disparo da notificação (mínimo: 1) |

---

## Respostas

### 201 — Tarefa criada com sucesso

```json
{
  "message": "Tarefa criada com sucesso.",
  "tarefaId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

### 400 — Campos obrigatórios ausentes

```json
{ "error": "Campos obrigatórios ausentes." }
```

### 400 — Antecedência mínima inválida

```json
{ "error": "Antecedência mínima deve ser de pelo menos 1 minuto." }
```

### 400 — Responsável não pertence ao grupo

```json
{ "error": "O responsável pela tarefa deve pertencer ao grupo familiar." }
```

### 401 — Token JWT ausente ou inválido

```json
{ "error": "Token não fornecido ou mal formatado." }
```

```json
{ "error": "Token inválido ou expirado." }
```

### 500 — Erro interno

```json
{ "error": "Erro ao processar a criação da tarefa." }
```

---

## Notas

- O campo `criado_por` é preenchido automaticamente com o ID do usuário autenticado.
- Uma entrada no `historico_tarefa` com `acao: "criacao"` é registrada automaticamente.
- Uma notificação é agendada para o `responsavel_id` com base em `data_hora_execucao - antecedencia_min`.
