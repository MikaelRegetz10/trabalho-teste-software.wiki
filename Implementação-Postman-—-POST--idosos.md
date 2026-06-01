# Implementação dos Testes no Postman — POST /idosos

## Configuração da requisição

**URL:** `POST http://localhost:8080/idosos`

### Headers
| Key           | Value                    |
|---------------|--------------------------|
| Content-Type  | application/json         |
| Authorization | Bearer {{authToken}}     |

---

## Caso de Teste CT01 — Cadastro com dados válidos

### Body (Request)
```json
{
  "nome": "Dona Cleonice",
  "dataNascimento": "1945-03-12",
  "observacoes": "Hipertensa, toma remédio às 8h e 20h"
}
```

### Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Idoso cadastrado com sucesso");
});

pm.test("Resposta contém idIdoso", function () {
    var json = pm.response.json();
    pm.expect(json.dados).to.have.property("idIdoso");
});

// Salva o idIdoso para uso nos testes de tarefa
pm.environment.set("idIdoso", pm.response.json().dados.idIdoso);
```

---

## Caso de Teste CT02 — Nome em branco

### Body (Request)
```json
{
  "nome": "",
  "dataNascimento": "1945-03-12"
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

## Caso de Teste CT03 — Data de nascimento inválida

### Body (Request)
```json
{
  "nome": "Dona Cleonice",
  "dataNascimento": "2026-15-40"
}
```

### Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de data inválida", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Data de nascimento inválida");
});
```

---

## Caso de Teste CT04 — Pessoa com menos de 60 anos

### Body (Request)
```json
{
  "nome": "Carlos Souza",
  "dataNascimento": "2000-05-10"
}
```

### Testes (Postman — Tests)
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de idade inválida", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Idade não corresponde a idoso");
});
```

---

## Caso de Teste CT05 — Sem token de autenticação

**Header Authorization:** removido

### Body (Request)
```json
{
  "nome": "Dona Cleonice",
  "dataNascimento": "1945-03-12"
}
```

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
