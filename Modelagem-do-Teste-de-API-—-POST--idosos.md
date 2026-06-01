# Modelagem do Teste de API — Cadastro de Idoso

**Endpoint:** `POST /idosos`

## Técnica Aplicada: Particionamento de Equivalência

O endpoint cadastra um idoso no sistema. Toda tarefa precisa estar vinculada a um idoso previamente cadastrado (RN06). As partições cobrem os campos obrigatórios do cadastro.

---

### Partições de Equivalência — Campo: Nome

| Índice | Partição          | Descrição           | Resultado Esperado     |
|--------|-------------------|---------------------|------------------------|
| P1     | Nome válido       | Texto não vazio     | Cadastro realizado     |
| P2     | Nome em branco    | Campo vazio         | Campo obrigatório      |

### Partições de Equivalência — Campo: Data de Nascimento

| Índice | Partição              | Descrição                              | Resultado Esperado           |
|--------|-----------------------|----------------------------------------|------------------------------|
| P3     | Data válida           | Formato YYYY-MM-DD, pessoa com 60+ anos| Cadastro realizado           |
| P4     | Data inválida         | Formato incorreto ou data inexistente  | Data de nascimento inválida  |
| P5     | Pessoa com menos de 60 anos | Data válida mas pessoa não idosa | Idade não corresponde a idoso|

### Partições de Equivalência — Autenticação

| Índice | Partição       | Descrição                    | Resultado Esperado |
|--------|----------------|------------------------------|--------------------|
| P6     | Token válido   | Usuário autenticado          | Cadastro realizado |
| P7     | Sem token      | Requisição sem autenticação  | Não autorizado     |

---

### Casos de Teste Derivados

**CT01 — Cadastro de idoso com dados válidos (P1 + P3 + P6)**
```json
{
  "nome": "Dona Cleonice",
  "dataNascimento": "1945-03-12",
  "observacoes": "Hipertensa, toma remédio às 8h e 20h"
}
```
Resultado esperado: `201 — Idoso cadastrado com sucesso`

---

**CT02 — Nome em branco (P2)**
```json
{
  "nome": "",
  "dataNascimento": "1945-03-12"
}
```
Resultado esperado: `400 — Campo obrigatório não informado`

---

**CT03 — Data de nascimento inválida (P4)**
```json
{
  "nome": "Dona Cleonice",
  "dataNascimento": "2026-15-40"
}
```
Resultado esperado: `400 — Data de nascimento inválida`

---

**CT04 — Pessoa com menos de 60 anos (P5)**
```json
{
  "nome": "Carlos Souza",
  "dataNascimento": "2000-05-10"
}
```
Resultado esperado: `400 — Idade não corresponde a idoso`

---

**CT05 — Sem token de autenticação (P7)**
```json
{
  "nome": "Dona Cleonice",
  "dataNascimento": "1945-03-12"
}
```
Header Authorization: ausente
Resultado esperado: `401 — Não autorizado`
