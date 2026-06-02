# Implementação no Postman — Teste de API 2: Aceitar Convite

## Endpoint

`POST http://localhost:3001/convites/{{conviteToken}}/aceitar`

---

## Configuração Padrão da Requisição

### Headers

| Key | Value |
|-----|-------|
| `Authorization` | `Bearer {{token}}` |

> **Variáveis de ambiente Postman:**
> - `{{token}}` — JWT obtido via `POST /auth/login`
> - `{{conviteToken}}` — Token de convite obtido via `POST /grupos/:grupoId/convites`

### Body

Não requer body.

---

## Caso de Teste 01 — Aceite bem-sucedido

> Pré-condição: ter gerado previamente um convite válido e salvo o token em `{{conviteToken}}`. O usuário autenticado ainda não deve ser membro do grupo.

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Convite aceito com sucesso. Você agora faz parte do grupo!");
});
```

---

## Caso de Teste 02 — Token de convite inexistente

**URL:** `POST http://localhost:3001/convites/token-invalido-000/aceitar`

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 404", function () {
    pm.response.to.have.status(404);
});

pm.test("Mensagem de convite não encontrado", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Convite não encontrado.");
});
```

---

## Caso de Teste 03 — Convite não pendente (já aceito ou expirado)

> Pré-condição: usar um token de convite cujo status não seja `pendente` (já aceito ou expirado).

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de convite não pendente", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.include("Este convite não está mais pendente");
});
```

---

## Caso de Teste 04 — Usuário já membro do grupo

> Pré-condição: o usuário autenticado já pertence ao grupo referenciado pelo convite.

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 409", function () {
    pm.response.to.have.status(409);
});

pm.test("Mensagem de usuário já membro", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Você já é membro deste grupo.");
});
```

---

## Caso de Teste 05 — Sem autenticação

### Headers (sem Authorization)

*(remover o header Authorization)*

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

1. Faça login via `POST /auth/login` e salve o JWT em `{{token}}`.
2. Gere um convite via `POST /grupos/{{grupoId}}/convites` e salve o `token` retornado em `{{conviteToken}}`.
3. Para CT01: autentique-se com um usuário diferente do que criou o convite e execute.
4. Para CT02: substitua `{{conviteToken}}` por um valor inválido qualquer.
5. Para CT03: reutilize um token já aceito ou expirado.
6. Para CT04: tente aceitar com o mesmo usuário que já está no grupo.
7. Para CT05: remova o header `Authorization` e execute.
