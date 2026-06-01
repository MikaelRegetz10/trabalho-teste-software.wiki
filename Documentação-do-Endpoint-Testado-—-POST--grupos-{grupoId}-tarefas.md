# Documentação do Endpoint Testado — POST /grupos/{grupoId}/tarefas

## Identificação

| Item            | Valor                                   |
|----------------|-----------------------------------------|
| **Método**      | `POST`                                  |
| **Rota**        | `/grupos/{grupoId}/tarefas`             |
| **Autenticação**| Bearer Token JWT (variável `{{token_jwt}}`) |
| **Tipo de corpo**| `application/json`                    |

---

## Descrição

Cria uma nova tarefa de cuidado dentro de um grupo familiar. A tarefa é associada a um idoso cadastrado no grupo e a um usuário responsável pela execução. Tarefas marcadas como críticas (`e_critica: true`) geram notificações com antecedência definida em minutos.

---

## Parâmetro de Rota

| Parâmetro  | Tipo   | Descrição                              |
|------------|--------|----------------------------------------|
| `grupoId`  | string | ID do grupo (gerado ao criar o grupo). Disponível via variável `{{grupo_id}}` no Postman. |

---

## Corpo da Requisição (Request Body)

```json
{
  "idoso_id": "<UUID do idoso>",
  "responsavel_id": "<UUID do usuário responsável>",
  "titulo": "Dar remédio de pressão",
  "descricao": "1 comprimido de Losartana 50mg com água.",
  "data_hora_execucao": "2026-06-01T08:00:00Z",
  "e_critica": true,
  "antecedencia_min": 15
}
```

### Campos

| Campo                 | Tipo      | Obrigatório | Restrições                            |
|----------------------|-----------|-------------|---------------------------------------|
| `idoso_id`           | `string`  | ✅ Sim      | UUID válido de idoso no grupo         |
| `responsavel_id`     | `string`  | ✅ Sim      | UUID válido de membro do grupo        |
| `titulo`             | `string`  | ✅ Sim      | Não pode ser vazio                    |
| `descricao`          | `string`  | ❌ Não      | Texto livre, pode ser omitido         |
| `data_hora_execucao` | `string`  | ✅ Sim      | Formato ISO 8601 (`YYYY-MM-DDTHH:MM:SSZ`) |
| `e_critica`          | `boolean` | ✅ Sim      | `true` ou `false`                     |
| `antecedencia_min`   | `integer` | ❌ Não      | Inteiro ≥ 0; relevante se `e_critica: true` |

---

## Respostas

### ✅ Sucesso — 201 Created

```json
{
  "tarefaId": "uuid-da-tarefa-criada"
}
```

O `tarefaId` retornado é automaticamente salvo na variável de ambiente `{{tarefa_id}}` pelo script de teste do Postman:

```javascript
const res = pm.response.json();
if (res.tarefaId) {
    pm.environment.set("tarefa_id", res.tarefaId);
}
```

---

### ❌ Erros

| Código | Situação                                              |
|--------|-------------------------------------------------------|
| `400`  | Corpo da requisição inválido (campo obrigatório ausente, tipo errado, formato de data incorreto) |
| `401`  | Token JWT ausente, inválido ou expirado               |
| `403`  | Usuário autenticado não é membro do grupo informado   |
| `404`  | `grupoId` ou `idoso_id` não encontrado                |

---

## Fluxo de Pré-condições

Para executar este endpoint com sucesso, os seguintes passos devem ser realizados antes:

```
1. POST /auth/register  →  Cria usuário (salva token_jwt)
2. POST /auth/login     →  Autentica (atualiza token_jwt)
3. POST /grupos         →  Cria grupo (salva grupo_id)
4. POST /grupos/{grupoId}/tarefas  →  Cria tarefa ← endpoint documentado
```

---

## Exemplo Completo de Requisição (cURL)

```bash
curl -X POST https://api.exemplo.com/grupos/{{grupo_id}}/tarefas \
  -H "Authorization: Bearer {{token_jwt}}" \
  -H "Content-Type: application/json" \
  -d '{
    "idoso_id": "uuid-do-idoso",
    "responsavel_id": "uuid-do-usuario",
    "titulo": "Dar remédio de pressão",
    "descricao": "1 comprimido de Losartana 50mg com água.",
    "data_hora_execucao": "2026-06-01T08:00:00Z",
    "e_critica": true,
    "antecedencia_min": 15
  }'
```

---

## Endpoints Relacionados

| Endpoint                                  | Método  | Finalidade                           |
|-------------------------------------------|---------|--------------------------------------|
| `/tarefas/{tarefaId}`                     | GET     | Buscar tarefa pelo ID                |
| `/tarefas/{tarefaId}/status`              | PATCH   | Atualizar status (`concluida`, etc.) |
| `/grupos/{grupoId}/historico`             | GET     | Ver histórico de tarefas do grupo    |

---

## Referências

- Collection Postman: item `"Tarefas"` em `VoLembrar_postman_collection.json`
- Autenticação: item `"Login"` com script de captura automática de token
