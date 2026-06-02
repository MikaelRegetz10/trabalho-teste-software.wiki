## Endpoint

`PATCH http://localhost:3001/tarefas/{{tarefaId}}/status`

---

## Configuração Padrão da Requisição

### Headers

| Key | Value |
|-----|-------|
| `Content-Type` | `application/json` |
| `Authorization` | `Bearer {{token}}` |

> **Variáveis de ambiente Postman:**
> - `{{token}}` — JWT obtido via `POST /auth/login`
> - `{{tarefaId}}` — UUID de uma tarefa existente no grupo do usuário autenticado (pode ser obtido via CT01 do Teste de API 3)

---

## Caso de Teste 01 — Status alterado com sucesso para "concluida"

### Body (Request)

```json
{ "status": "concluida" }
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso para concluida", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Status alterado com sucesso para concluida.");
});
```

---

## Caso de Teste 02 — Status inválido

### Body (Request)

```json
{ "status": "em_andamento" }
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de status inválido", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Status informado é inválido.");
});
```

---

## Caso de Teste 03 — Tarefa não encontrada

**URL:** `PATCH http://localhost:3001/tarefas/tarefa-inexistente-000/status`

### Body (Request)

```json
{ "status": "concluida" }
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de tarefa não encontrada", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.include("inexistente");
});
```

---

## Caso de Teste 04 — Sem autenticação

### Headers (sem Authorization)

| Key | Value |
|-----|-------|
| `Content-Type` | `application/json` |

### Body (Request)

```json
{ "status": "concluida" }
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
   - Crie uma tarefa via `POST /grupos/{{grupoId}}/tarefas` e salve o `tarefaId` retornado em `{{tarefaId}}`.
3. Execute os casos de teste na ordem acima.
4. Para CT03, substitua `{{tarefaId}}` diretamente na URL por um valor inválido.
5. Para CT04, remova o header `Authorization` antes de executar.
