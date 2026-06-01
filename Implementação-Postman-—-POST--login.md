# Implementação dos Testes no Postman — POST /login

## Configuração da requisição

**URL:** `POST http://localhost:8080/login`

### Headers
| Key          | Value            |
|--------------|------------------|
| Content-Type | application/json |

**Autenticação:** Não aplicável (este endpoint gera o token).

---

## Caso de Teste CT01 — Login com credenciais válidas

### Body (Request)
```json
{
  "email": "maria@email.com",
  "senha": "senha123"
}
```

### Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Login realizado com sucesso");
});

pm.test("Resposta contém token JWT", function () {
    var json = pm.response.json();
    pm.expect(json.dados).to.have.property("token");
    pm.expect(json.dados.token).to.be.a("string").and.not.empty;
});

// Salva o token como variável de ambiente para uso em outros testes
pm.environment.set("authToken", pm.response.json().dados.token);
```

---

## Caso de Teste CT02 — E-mail não cadastrado

### Body (Request)
```json
{
  "email": "desconhecido@email.com",
  "senha": "senha123"
}
```

### Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de usuário não encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Usuário não encontrado");
});
```

---

## Caso de Teste CT03 — Senha incorreta

### Body (Request)
```json
{
  "email": "maria@email.com",
  "senha": "errada999"
}
```

### Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de senha incorreta", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Senha incorreta");
});
```

---

## Caso de Teste CT04 — Senha em branco

### Body (Request)
```json
{
  "email": "maria@email.com",
  "senha": ""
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