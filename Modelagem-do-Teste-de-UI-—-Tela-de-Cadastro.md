# Modelagem do Teste de Interface — Tela de Cadastro de Usuário

## Técnica Aplicada: Tabela de Decisão

### Interface testada
Tela de cadastro do VôLembrar com campos: Nome, E-mail, Senha e Confirmar Senha.

---

### Tabela de Decisão

| Condição / Regra                    | CT01 | CT02 | CT03 | CT04 | CT05 |
|-------------------------------------|------|------|------|------|------|
| C1 — Nome preenchido                | S    | N    | S    | S    | S    |
| C2 — E-mail válido                  | S    | S    | N    | S    | S    |
| C3 — Senha ≥ 8 caracteres          | S    | S    | S    | N    | S    |
| C4 — Confirmação igual à senha      | S    | S    | S    | S    | N    |
| **Resultado esperado**              | Cadastro realizado | Nome obrigatório | E-mail inválido | Senha inválida | Senhas não conferem |

---

### Casos de Teste Derivados

**CT01 — Cadastro com dados válidos**

| Campo            | Valor            |
|------------------|------------------|
| Nome             | Maria Silva      |
| E-mail           | maria@email.com  |
| Senha            | senha123         |
| Confirmar Senha  | senha123         |

Resultado esperado: `Cadastro realizado com sucesso`

---

**CT02 — Nome obrigatório**

| Campo            | Valor            |
|------------------|------------------|
| Nome             | (vazio)          |
| E-mail           | maria@email.com  |
| Senha            | senha123         |
| Confirmar Senha  | senha123         |

Resultado esperado: `Nome obrigatório`

---

**CT03 — E-mail inválido**

| Campo            | Valor            |
|------------------|------------------|
| Nome             | Maria Silva      |
| E-mail           | mariaemail.com   |
| Senha            | senha123         |
| Confirmar Senha  | senha123         |

Resultado esperado: `E-mail inválido`

---

**CT04 — Senha inválida (menos de 8 caracteres)**

| Campo            | Valor     |
|------------------|-----------|
| Nome             | Maria Silva |
| E-mail           | maria@email.com |
| Senha            | 123       |
| Confirmar Senha  | 123       |

Resultado esperado: `Senha inválida`

---

**CT05 — Senhas não conferem**

| Campo            | Valor          |
|------------------|----------------|
| Nome             | Maria Silva    |
| E-mail           | maria@email.com|
| Senha            | senha123       |
| Confirmar Senha  | 321abcde       |

Resultado esperado: `Senhas não conferem`