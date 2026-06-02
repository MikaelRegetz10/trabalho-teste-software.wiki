## Endpoint

`POST /grupos/:grupoId/tarefas`

---

## Técnica: Particionamento de Equivalência

### Campos analisados: campos obrigatórios do body e condições de autorização

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Campos obrigatórios ausentes | Body enviado sem um ou mais dos campos `idoso_id`, `responsavel_id`, `titulo`, `data_hora_execucao` ou `antecedencia_min` | 400 — Campos obrigatórios ausentes |
| P2 | Antecedência mínima inválida | Campo `antecedencia_min` enviado com valor menor que 1 | 400 — Antecedência mínima deve ser de pelo menos 1 minuto |
| P3 | Responsável não pertence ao grupo | `responsavel_id` válido, porém o usuário não é membro do grupo | 400 — O responsável pela tarefa deve pertencer ao grupo familiar |
| P4 | Token JWT ausente | Requisição sem header `Authorization` | 401 — Token não fornecido ou mal formatado |
| P5 | Dados válidos | Token JWT válido, todos os campos obrigatórios preenchidos e responsável membro do grupo | 201 — Tarefa criada com sucesso |

---

## Casos de Teste Derivados

### CT01 — Partição P1: Campos obrigatórios ausentes

**Request Body:**
```json
{
  "titulo": "Dar medicação"
}
```

**Resultado esperado:** `400 Bad Request`
```json
{ "error": "Campos obrigatórios ausentes." }
```

---

### CT02 — Partição P2: Antecedência mínima inválida

**Request Body:**
```json
{
  "idoso_id": "{{idosoId}}",
  "responsavel_id": "{{userId}}",
  "titulo": "Dar medicação",
  "data_hora_execucao": "2026-06-10T08:00:00Z",
  "antecedencia_min": 0
}
```

**Resultado esperado:** `400 Bad Request`
```json
{ "error": "Antecedência mínima deve ser de pelo menos 1 minuto." }
```

---

### CT03 — Partição P3: Responsável não pertence ao grupo

**Headers:** `Authorization: Bearer <token_valido>`

**Request Body:**
```json
{
  "idoso_id": "{{idosoId}}",
  "responsavel_id": "{{usuarioDeOutroGrupoId}}",
  "titulo": "Dar medicação",
  "data_hora_execucao": "2026-06-10T08:00:00Z",
  "antecedencia_min": 30
}
```

**Resultado esperado:** `400 Bad Request`
```json
{ "error": "O responsável pela tarefa deve pertencer ao grupo familiar." }
```

---

### CT04 — Partição P4: Sem autenticação

**Headers:** *(sem Authorization)*

**Request Body:**
```json
{
  "idoso_id": "{{idosoId}}",
  "responsavel_id": "{{userId}}",
  "titulo": "Dar medicação",
  "data_hora_execucao": "2026-06-10T08:00:00Z",
  "antecedencia_min": 30
}
```

**Resultado esperado:** `401 Unauthorized`
```json
{ "error": "Token não fornecido ou mal formatado." }
```

---

### CT05 — Partição P5: Dados válidos

**Headers:** `Authorization: Bearer <token_valido>`

**Request Body:**
```json
{
  "idoso_id": "{{idosoId}}",
  "responsavel_id": "{{userId}}",
  "titulo": "Dar medicação",
  "descricao": "Administrar 1 comprimido de losartana",
  "data_hora_execucao": "2026-06-10T08:00:00Z",
  "e_critica": false,
  "antecedencia_min": 30
}
```

**Resultado esperado:** `201 Created`
```json
{
  "message": "Tarefa criada com sucesso.",
  "tarefaId": "<uuid>"
}
```
