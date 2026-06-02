# Modelagem do Teste de Interface — Tela de Login

## Técnica Aplicada: Particionamento de Equivalência

### Interface testada
Tela de login do VôLembrar com campos: E-mail e Senha, e botão "Entrar".

---

### Partições de Equivalência — Campo: E-mail

| Índice | Partição          | Descrição                          | Resultado Esperado         |
|--------|-------------------|------------------------------------|----------------------------|
| P1     | E-mail válido cadastrado  | Formato correto e existente no sistema | Login realizado        |
| P2     | E-mail não cadastrado     | Formato correto mas inexistente    | Usuário não encontrado     |
| P3     | E-mail em branco          | Campo vazio                        | Campo obrigatório          |

### Partições de Equivalência — Campo: Senha

| Índice | Partição          | Descrição                          | Resultado Esperado         |
|--------|-------------------|------------------------------------|----------------------------|
| P4     | Senha correta     | Senha correspondente ao e-mail     | Login realizado            |
| P5     | Senha incorreta   | Senha errada para o e-mail         | Senha incorreta            |
| P6     | Senha em branco   | Campo vazio                        | Campo obrigatório          |

---

### Casos de Teste Derivados

**CT01 — Login com credenciais válidas (P1 + P4)**

| Campo  | Valor           |
|--------|-----------------|
| E-mail | maria@email.com |
| Senha  | senha123        |

Resultado esperado: `Login realizado com sucesso`

---

**CT02 — E-mail não cadastrado (P2)**

| Campo  | Valor                  |
|--------|------------------------|
| E-mail | desconhecido@email.com |
| Senha  | senha123               |

Resultado esperado: `Usuário não encontrado`

---

**CT03 — Senha incorreta (P5)**

| Campo  | Valor           |
|--------|-----------------|
| E-mail | maria@email.com |
| Senha  | errada999       |

Resultado esperado: `Senha incorreta`

---

**CT04 — E-mail em branco (P3)**

| Campo  | Valor    |
|--------|----------|
| E-mail | (vazio)  |
| Senha  | senha123 |

Resultado esperado: `Campo obrigatório`