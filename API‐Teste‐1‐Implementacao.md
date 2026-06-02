# Implementação no Postman — Teste de API 1: Enviar Convite

## Endpoint

`POST http://localhost:3001/grupos/{{grupoId}}/convites`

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

---

## Caso de Teste 01 — Convite gerado com sucesso

### Body (Request)

```json
{
  "email_convidado": "familiar@email.com"
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Convite gerado com sucesso.");
});

pm.test("Token de convite presente na resposta", function () {
    var json = pm.response.json();
    pm.expect(json.token).to.be.a("string");
    pm.expect(json.token).to.have.length.above(0);
    pm.environment.set("conviteToken", json.token);
});
```

---

## Caso de Teste 02 — E-mail não informado

### Body (Request)

```json
{}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de e-mail obrigatório", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("E-mail do convidado obrigatório.");
});
```

---

## Caso de Teste 03 — Sem autenticação

### Headers (sem Authorization)

| Key | Value |
|-----|-------|
| `Content-Type` | `application/json` |

### Body (Request)

```json
{
  "email_convidado": "familiar@email.com"
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de erro de token ausente", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Token não fornecido ou mal formatado.");
});
```

---

## Caso de Teste 04 — Usuário não membro do grupo

> Utilizar um `grupoId` ao qual o usuário autenticado **não pertence**.

### Body (Request)

```json
{
  "email_convidado": "familiar@email.com"
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 403", function () {
    pm.response.to.have.status(403);
});

pm.test("Mensagem de acesso negado", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Acesso negado. Você não é membro deste grupo.");
});
```

---

## Passo a Passo para Configuração e Execução

1. Importe a collection do projeto no Postman.
2. Configure as variáveis de ambiente:
   - Faça login via `POST /auth/login` e salve o JWT retornado em `{{token}}`.
   - Salve o `grupoId` do grupo do usuário em `{{grupoId}}`.
3. Execute os casos de teste na ordem acima.
4. Para o CT04, substitua temporariamente `{{grupoId}}` por um UUID de grupo ao qual o usuário não pertence.
