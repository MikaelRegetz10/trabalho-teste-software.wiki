# Implementação dos Testes no Postman — PATCH /tarefas/{id}/concluir

## Configuração da requisição

**URL:** `PATCH http://localhost:8080/tarefas/{{tarefaId}}/concluir`

> Defina `tarefaId` como variável de ambiente no Postman.

### Headers
| Key           | Value                        |
|---------------|------------------------------|
| Content-Type  | application/json             |
| Authorization | Bearer {{authToken}}         |

> `authToken` deve ser obtido previamente via `POST /login` e salvo como variável de ambiente.

---

## Caso de Teste CT01 — Concluir tarefa pendente com sucesso

**Variáveis:** `tarefaId = tarefa01`, `authToken = {token_válido}`

**Body:** sem body

### Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de tarefa concluída", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Tarefa marcada como concluída");
});

pm.test("Status da tarefa é CONCLUIDA", function () {
    var json = pm.response.json();
    pm.expect(json.dados.status).to.eql("CONCLUIDA");
});

pm.test("Resposta contém dataConclusao", function () {
    var json = pm.response.json();
    pm.expect(json.dados).to.have.property("dataConclusao");
});
```

---

## Caso de Teste CT02 — ID de tarefa inexistente

**Variáveis:** `tarefaId = id_que_nao_existe`

### Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de tarefa não encontrada", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Tarefa não encontrada");
});
```

---

## Caso de Teste CT03 — Tarefa de outro grupo familiar

**Variáveis:** `tarefaId = tarefa_outro_grupo`

### Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 403", function () {
    pm.response.to.have.status(403);
});

pm.test("Mensagem de acesso negado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Acesso negado");
});
```

---

## Caso de Teste CT04 — Tarefa já concluída

**Variáveis:** `tarefaId = tarefa01` (executar após CT01)

### Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 409", function () {
    pm.response.to.have.status(409);
});

pm.test("Mensagem de tarefa já concluída", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Tarefa já foi concluída");
});
```

---

## Caso de Teste CT05 — Sem token de autenticação

**Header Authorization:** removido

### Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de não autorizado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Não autorizado");
});
```

