## Endpoint

`POST http://localhost:3001/grupos/{{grupoId}}/tarefas`

---

## Configuração Padrão da Requisição

### Headers

| Key | Value |
|-----|-------|
| `Content-Type` | `application/json` |
| `Authorization` | `Bearer {{token}}` |

> **Variáveis de ambiente Postman:**
> - `{{token}}` — JWT obtido via `POST /auth/login`
> - `{{grupoId}}` — UUID do grupo do usuário autenticado
> - `{{idosoId}}` — UUID do idoso vinculado ao grupo
> - `{{userId}}` — UUID do usuário autenticado (membro do grupo)
> - `{{usuarioDeOutroGrupoId}}` — UUID de um usuário que não pertence ao grupo (para CT03)

---

## Caso de Teste 01 — Tarefa criada com sucesso

### Body (Request)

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

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Tarefa criada com sucesso.");
});

pm.test("tarefaId presente na resposta", function () {
    var json = pm.response.json();
    pm.expect(json.tarefaId).to.be.a("string");
    pm.expect(json.tarefaId).to.have.length.above(0);
    pm.environment.set("tarefaId", json.tarefaId);
});
```

---

## Caso de Teste 02 — Campos obrigatórios ausentes

### Body (Request)

```json
{
  "titulo": "Dar medicação"
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de campos ausentes", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Campos obrigatórios ausentes.");
});
```

---

## Caso de Teste 03 — Antecedência mínima inválida

### Body (Request)

```json
{
  "idoso_id": "{{idosoId}}",
  "responsavel_id": "{{userId}}",
  "titulo": "Dar medicação",
  "data_hora_execucao": "2026-06-10T08:00:00Z",
  "antecedencia_min": 0
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de antecedência inválida", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Antecedência mínima deve ser de pelo menos 1 minuto.");
});
```

---

## Caso de Teste 04 — Responsável não pertence ao grupo

> Utilizar um `responsavel_id` de um usuário que **não é membro** do grupo.

### Body (Request)

```json
{
  "idoso_id": "{{idosoId}}",
  "responsavel_id": "{{usuarioDeOutroGrupoId}}",
  "titulo": "Dar medicação",
  "data_hora_execucao": "2026-06-10T08:00:00Z",
  "antecedencia_min": 30
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de responsável inválido", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("O responsável pela tarefa deve pertencer ao grupo familiar.");
});
```

---

## Caso de Teste 05 — Sem autenticação

### Headers (sem Authorization)

| Key | Value |
|-----|-------|
| `Content-Type` | `application/json` |

### Body (Request)

```json
{
  "idoso_id": "{{idosoId}}",
  "responsavel_id": "{{userId}}",
  "titulo": "Dar medicação",
  "data_hora_execucao": "2026-06-10T08:00:00Z",
  "antecedencia_min": 30
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de token ausente", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Token não fornecido ou mal formatado.");
});
```

---

## Passo a Passo para Configuração e Execução

1. Importe a collection do projeto no Postman.
2. Configure as variáveis de ambiente:
   - Faça login via `POST /auth/login` e salve o JWT em `{{token}}`.
   - Salve o `grupoId` do grupo do usuário em `{{grupoId}}`.
   - Salve o `idosoId` vinculado ao grupo em `{{idosoId}}`.
   - Salve o `userId` do usuário autenticado em `{{userId}}`.
3. Execute os casos de teste na ordem acima.
4. Para CT04, preencha `{{usuarioDeOutroGrupoId}}` com o UUID de um usuário que não pertença ao grupo.
5. Para CT05, remova temporariamente o header `Authorization`.
