# Modelagem do Teste de Interface — Tela de Cadastro de Idoso

## Técnica Aplicada: Tabela de Decisão

### Interface testada
Formulário de cadastro de idoso no VôLembrar, com campos: Nome, Data de Nascimento e Observações.

---

### Tabela de Decisão

| Condição / Regra                   | CT01 | CT02 | CT03 | CT04 |
|------------------------------------|------|------|------|------|
| C1 — Nome preenchido               | S    | N    | S    | S    |
| C2 — Data de nascimento válida     | S    | S    | N    | S    |
| C3 — Pessoa com 60 anos ou mais    | S    | S    | —    | N    |
| **Resultado esperado**             | Idoso cadastrado | Nome obrigatório | Data inválida | Idade não corresponde a idoso |

---

### Casos de Teste Derivados

**CT01 — Cadastro com dados válidos**

| Campo              | Valor                               |
|--------------------|-------------------------------------|
| Nome               | Dona Cleonice                       |
| Data de Nascimento | 12/03/1945                          |
| Observações        | Hipertensa, toma remédio às 8h e 20h|

Resultado esperado: `Idoso cadastrado com sucesso`

---

**CT02 — Nome obrigatório**

| Campo              | Valor      |
|--------------------|------------|
| Nome               | (vazio)    |
| Data de Nascimento | 12/03/1945 |

Resultado esperado: `Nome obrigatório`

---

**CT03 — Data de nascimento inválida**

| Campo              | Valor      |
|--------------------|------------|
| Nome               | Dona Cleonice |
| Data de Nascimento | 40/15/2026 |

Resultado esperado: `Data de nascimento inválida`

---

**CT04 — Pessoa com menos de 60 anos**

| Campo              | Valor      |
|--------------------|------------|
| Nome               | Carlos Souza |
| Data de Nascimento | 10/05/2000 |

Resultado esperado: `Idade não corresponde a idoso`