# Implementação dos Testes no Postman — VoLembrar

## Visão Geral

Esta página descreve a implementação dos casos de teste modelados para o endpoint `POST /grupos/{grupoId}/tarefas` utilizando o Postman. Os testes cobrem os casos de equivalência e limites definidos na modelagem.

A collection completa está disponível no arquivo [`VoLembrar_postman_collection.json`](../blob/main/VoLembrar_postman_collection.json) na raiz do repositório.

---

## Configuração do Ambiente

### Variáveis de Ambiente Utilizadas

| Variável         | Origem                            | Descrição                         |
|-----------------|-----------------------------------|------------------------------------|
| `url`           | Manual                            | URL base da API (ex: `http://localhost:3000`) |
| `token_jwt`     | Script automático no Login/Registro | Token de autenticação JWT        |
| `grupo_id`      | Script automático em Grupo        | ID do grupo criado                 |
| `tarefa_id`     | Script automático em Tarefas      | ID da tarefa criada                |
| `usuario_id`    | Manual                            | ID do usuário para uso nos testes  |

### Scripts de Captura Automática de Variáveis

**No request `Login`:**
```javascript
const res = pm.response.json();
if (res.token) {
    pm.environment.set("token_jwt", res.token);
}
```

**No request `Grupo`:**
```javascript
const res = pm.response.json();
if (res.grupoId) {
    pm.environment.set("grupo_id", res.grupoId);
}
```

**No request `Tarefas`:**
```javascript
const res = pm.response.json();
if (res.tarefaId) {
    pm.environment.set("tarefa_id", res.tarefaId);
}
```

---

## Implementação dos Casos de Teste

### CT01 — Criar tarefa crítica com todos os campos válidos

**Request:** `POST {{url}}/grupos/{{grupo_id}}/tarefas`

**Body:**
```json
{
  "idoso_id": "{{idoso_id}}",
  "responsavel_id": "{{usuario_id}}",
  "titulo": "Dar remédio de pressão",
  "descricao": "1 comprimido de Losartana 50mg com água.",
  "data_hora_execucao": "2026-06-01T08:00:00Z",
  "e_critica": true,
  "antecedencia_min": 15
}
```

**Script de Teste (Tests tab):**
```javascript
pm.test("CT01 - Status deve ser 201 Created", function () {
    pm.response.to.have.status(201);
});

pm.test("CT01 - Resposta deve conter tarefaId", function () {
    const res = pm.response.json();
    pm.expect(res).to.have.property("tarefaId");
    pm.expect(res.tarefaId).to.be.a("string").and.not.empty;
});

const res = pm.response.json();
if (res.tarefaId) {
    pm.environment.set("tarefa_id", res.tarefaId);
}
```

---

### CT02 — Criar tarefa não crítica com antecedência padrão

**Body:**
```json
{
  "idoso_id": "{{idoso_id}}",
  "responsavel_id": "{{usuario_id}}",
  "titulo": "Acompanhar caminhada",
  "descricao": "Apoiar idoso durante caminhada de 20 minutos.",
  "data_hora_execucao": "2026-06-02T07:00:00Z",
  "e_critica": false,
  "antecedencia_min": 10
}
```

**Script de Teste:**
```javascript
pm.test("CT02 - Status deve ser 201 Created", function () {
    pm.response.to.have.status(201);
});

pm.test("CT02 - Tarefa não crítica criada com sucesso", function () {
    const res = pm.response.json();
    pm.expect(res).to.have.property("tarefaId");
});
```

---

### CT03 — Criar tarefa sem campo `titulo` (obrigatório ausente)

**Body:**
```json
{
  "idoso_id": "{{idoso_id}}",
  "responsavel_id": "{{usuario_id}}",
  "data_hora_execucao": "2026-06-01T08:00:00Z",
  "e_critica": true,
  "antecedencia_min": 15
}
```

**Script de Teste:**
```javascript
pm.test("CT03 - Status deve ser 400 Bad Request", function () {
    pm.response.to.have.status(400);
});

pm.test("CT03 - Resposta deve indicar campo titulo obrigatório", function () {
    const res = pm.response.json();
    pm.expect(res).to.have.property("message");
});
```

---

### CT04 — Criar tarefa com `titulo` vazio

**Body:**
```json
{
  "idoso_id": "{{idoso_id}}",
  "responsavel_id": "{{usuario_id}}",
  "titulo": "",
  "data_hora_execucao": "2026-06-01T08:00:00Z",
  "e_critica": true,
  "antecedencia_min": 15
}
```

**Script de Teste:**
```javascript
pm.test("CT04 - Status deve ser 400 Bad Request", function () {
    pm.response.to.have.status(400);
});
```

---

### CT05 — Criar tarefa com `data_hora_execucao` em formato incorreto

**Body:**
```json
{
  "idoso_id": "{{idoso_id}}",
  "responsavel_id": "{{usuario_id}}",
  "titulo": "Dar remédio",
  "data_hora_execucao": "01/06/2026 08:00",
  "e_critica": true,
  "antecedencia_min": 15
}
```

**Script de Teste:**
```javascript
pm.test("CT05 - Status deve ser 400 Bad Request (formato de data inválido)", function () {
    pm.response.to.have.status(400);
});
```

---

### CT07 — Criar tarefa com `antecedencia_min` negativo (limite inferior)

**Body:**
```json
{
  "idoso_id": "{{idoso_id}}",
  "responsavel_id": "{{usuario_id}}",
  "titulo": "Dar remédio",
  "data_hora_execucao": "2026-06-01T08:00:00Z",
  "e_critica": true,
  "antecedencia_min": -1
}
```

**Script de Teste:**
```javascript
pm.test("CT07 - Status deve ser 400 Bad Request (antecedencia_min negativo)", function () {
    pm.response.to.have.status(400);
});
```

---

### CT10 — Criar tarefa sem token de autenticação

**Configuração:** Remover o header `Authorization` (desabilitar autenticação Bearer no request).

**Script de Teste:**
```javascript
pm.test("CT10 - Status deve ser 401 Unauthorized (sem token)", function () {
    pm.response.to.have.status(401);
});
```

---

### CT11 — Criar tarefa com token JWT inválido

**Configuração:** Colocar manualmente um token inválido: `Bearer token_invalido_para_teste`.

**Script de Teste:**
```javascript
pm.test("CT11 - Status deve ser 401 Unauthorized (token inválido)", function () {
    pm.response.to.have.status(401);
});
```

---

### CT12 — Criar tarefa com `antecedencia_min` = 0 (valor limite mínimo válido)

**Body:**
```json
{
  "idoso_id": "{{idoso_id}}",
  "responsavel_id": "{{usuario_id}}",
  "titulo": "Aferição de pressão",
  "descricao": "Verificar pressão arterial com aparelho digital.",
  "data_hora_execucao": "2026-06-01T09:00:00Z",
  "e_critica": true,
  "antecedencia_min": 0
}
```

**Script de Teste:**
```javascript
pm.test("CT12 - Status deve ser 201 Created (antecedencia_min = 0 é válido)", function () {
    pm.response.to.have.status(201);
});
```

---

## Ordem de Execução Recomendada (Collection Runner)

```
1. Registro
2. Login
3. Grupo
4. CT01 - Tarefa válida crítica
5. CT02 - Tarefa válida não crítica
6. CT03 - Sem titulo
7. CT04 - Titulo vazio
8. CT05 - Data formato errado
9. CT07 - antecedencia_min negativo
10. CT10 - Sem token
11. CT11 - Token inválido
12. CT12 - antecedencia_min = 0
```

---

## Referências

- Arquivo da collection: [`VoLembrar_postman_collection.json`](../blob/main/VoLembrar_postman_collection.json)
- Modelagem dos casos de teste: [Modelagem do Teste de API](./Modelagem-Teste-de-API)
