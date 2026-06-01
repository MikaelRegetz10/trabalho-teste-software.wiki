# Implementação dos Testes no Postman — POST /usuarios

## Configuração da requisição

**URL:** `POST http://localhost:8080/usuarios`

### Headers
| Key          | Value            |
|--------------|------------------|
| Content-Type | application/json |

**Autenticação:** Não aplicável (endpoint público de cadastro).

---

## Caso de Teste CT01 — Cadastro com dados válidos

### Body (Request)
```json
{
  "nome": "Maria Silva",
  "email": "maria@email.com",
  "senha": "senha123"
}
```

### Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Usuário cadastrado com sucesso");
});

pm.test("Resposta contém idUsuario", function () {
    var json = pm.response.json();
    pm.expect(json.dados).to.have.property("idUsuario");
});
```

---

## Caso de Teste CT02 — E-mail inválido

### Body (Request)
```json
{
  "nome": "Maria Silva",
  "email": "mariaemail.com",
  "senha": "senha123"
}
```

### Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de e-mail", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("E-mail inválido");
});
```

---

## Caso de Teste CT03 — E-mail em branco

### Body (Request)
```json
{
  "nome": "Maria Silva",
  "email": "",
  "senha": "senha123"
}
```

### Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de campo obrigatório", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Campo obrigatório não informado");
});
```

---

## Caso de Teste CT04 — Senha curta

### Body (Request)
```json
{
  "nome": "Maria Silva",
  "email": "maria@email.com",
  "senha": "abc"
}
```

### Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de senha inválida", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Senha inválida");
});
```

---

## Caso de Teste CT05 — E-mail já cadastrado

### Body (Request)
```json
{
  "nome": "João Souza",
  "email": "maria@email.com",
  "senha": "outrasenha1"
}
```

### Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 409", function () {
    pm.response.to.have.status(409);
});

pm.test("Mensagem de e-mail duplicado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("E-mail já cadastrado");
});