# ALUNO 1 — Lucas Oliveira Teles
# Sistema VôLembrar
# Testes: POST /usuarios (cadastro) e POST /login
# + 2 testes de UI: Tela de Cadastro e Tela de Login

## PERGUNTA 1 — Modelagem do 1º Teste de API

# Modelagem do Teste de API — Cadastro de Usuário

**Endpoint:** `POST /usuarios`

## Técnica Aplicada: Particionamento de Equivalência

O endpoint de cadastro recebe nome, e-mail e senha. As partições foram definidas para cada campo, considerando entradas válidas e inválidas.

---

### Partições de Equivalência — Campo: E-mail

| Índice | Partição         | Descrição                              | Resultado Esperado        |
|--------|------------------|----------------------------------------|---------------------------|
| P1     | E-mail válido    | Formato correto com @ e domínio        | Cadastro realizado         |
| P2     | E-mail inválido  | Sem @, sem domínio ou formato incorreto| E-mail inválido            |
| P3     | E-mail em branco | Campo vazio                            | Campo obrigatório          |
| P4     | E-mail duplicado | Já cadastrado no sistema               | E-mail já cadastrado       |

### Partições de Equivalência — Campo: Senha

| Índice | Partição            | Descrição                        | Resultado Esperado  |
|--------|---------------------|----------------------------------|---------------------|
| P5     | Senha válida        | 8 ou mais caracteres             | Cadastro realizado  |
| P6     | Senha curta         | Menos de 8 caracteres            | Senha inválida      |
| P7     | Senha em branco     | Campo vazio                      | Campo obrigatório   |

### Partições de Equivalência — Campo: Nome

| Índice | Partição           | Descrição                        | Resultado Esperado  |
|--------|--------------------|----------------------------------|---------------------|
| P8     | Nome válido        | Texto não vazio                  | Cadastro realizado  |
| P9     | Nome em branco     | Campo vazio                      | Campo obrigatório   |

---

### Casos de Teste Derivados

**CT01 — Cadastro com dados válidos (P1 + P5 + P8)**
```json
{
  "nome": "Maria Silva",
  "email": "maria@email.com",
  "senha": "senha123"
}
```
Resultado esperado: `201 — Usuário cadastrado com sucesso`

---

**CT02 — E-mail inválido (P2)**
```json
{
  "nome": "Maria Silva",
  "email": "mariaemail.com",
  "senha": "senha123"
}
```
Resultado esperado: `400 — E-mail inválido`

---

**CT03 — E-mail em branco (P3)**
```json
{
  "nome": "Maria Silva",
  "email": "",
  "senha": "senha123"
}
```
Resultado esperado: `400 — Campo obrigatório`

---

**CT04 — Senha curta (P6)**
```json
{
  "nome": "Maria Silva",
  "email": "maria@email.com",
  "senha": "abc"
}
```
Resultado esperado: `400 — Senha inválida`

---

**CT05 — E-mail já cadastrado (P4)**
```json
{
  "nome": "João Souza",
  "email": "maria@email.com",
  "senha": "outrasenha1"
}
```
Resultado esperado: `409 — E-mail já cadastrado`