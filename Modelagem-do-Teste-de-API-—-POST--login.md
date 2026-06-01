# Modelagem do Teste de API — Login de Usuário

**Endpoint:** `POST /login`

## Técnica Aplicada: Tabela de Decisão

O endpoint de login combina duas condições principais: e-mail cadastrado e senha correta. A tabela de decisão cobre todas as combinações relevantes.

---

### Tabela de Decisão

| Condição / Regra              | CT01 | CT02 | CT03 | CT04 |
|-------------------------------|------|------|------|------|
| C1 — E-mail cadastrado        | S    | N    | S    | S    |
| C2 — Senha correta            | S    | —    | N    | —    |
| C3 — Campos preenchidos       | S    | S    | S    | N    |
| **Resultado esperado**        | Login realizado | Usuário não encontrado | Senha incorreta | Campo obrigatório |

---

### Casos de Teste Derivados

**CT01 — Login com credenciais válidas**
```json
{
  "email": "maria@email.com",
  "senha": "senha123"
}
```
Resultado esperado: `200 — Login realizado com sucesso` + token JWT

---

**CT02 — E-mail não cadastrado**
```json
{
  "email": "desconhecido@email.com",
  "senha": "senha123"
}
```
Resultado esperado: `401 — Usuário não encontrado`

---

**CT03 — Senha incorreta**
```json
{
  "email": "maria@email.com",
  "senha": "errada999"
}
```
Resultado esperado: `401 — Senha incorreta`

---

**CT04 — Campo obrigatório ausente (senha vazia)**
```json
{
  "email": "maria@email.com",
  "senha": ""
}
```
Resultado esperado: `400 — Campo obrigatório não informado`