# Modelagem do Teste de API — VoLembrar

## Visão Geral do Projeto

O **VoLembrar** é uma API REST para gerenciamento colaborativo de cuidados com idosos. Ela permite que familiares e cuidadores se organizem em grupos, criando e acompanhando tarefas críticas como administração de medicamentos e consultas médicas.

---

## Técnica de Modelagem Aplicada: Particionamento em Classes de Equivalência + Análise de Valor Limite

A técnica escolhida combina **Particionamento em Classes de Equivalência (PCE)** e **Análise de Valor Limite (AVL)**, abordadas durante o curso. Essa combinação é ideal para APIs REST pois permite cobrir tanto os fluxos válidos quanto os inválidos com um número reduzido de casos de teste.

### Justificativa da Técnica

- A API possui múltiplos endpoints com entradas bem definidas (campos de formulário JSON), o que favorece a partição em classes de equivalência.
- Campos como `data_nascimento_idoso`, `antecedencia_min` e tokens têm limites naturais exploráveis pela AVL.
- O fluxo de autenticação (JWT) cria dependência entre testes, o que exige planejamento do estado.

---

## Endpoint Modelado: `POST /grupos/{grupoId}/tarefas`

### Descrição do Endpoint

Cria uma nova tarefa dentro de um grupo. Requer autenticação via Bearer Token JWT. A tarefa é associada a um idoso e a um responsável pelo grupo.

### Parâmetros de Entrada

| Campo                | Tipo      | Obrigatório | Descrição                                      |
|---------------------|-----------|-------------|------------------------------------------------|
| `idoso_id`          | string    | Sim         | UUID do idoso vinculado ao grupo               |
| `responsavel_id`    | string    | Sim         | UUID do usuário responsável pela tarefa        |
| `titulo`            | string    | Sim         | Título da tarefa (ex: "Dar remédio de pressão")|
| `descricao`         | string    | Não         | Detalhes da tarefa                             |
| `data_hora_execucao`| datetime  | Sim         | Data/hora de execução no formato ISO 8601      |
| `e_critica`         | boolean   | Sim         | Indica se a tarefa é crítica                   |
| `antecedencia_min`  | integer   | Não         | Minutos de antecedência para notificação       |

---

## Classes de Equivalência Identificadas

### Campo: `titulo`

| Classe | Tipo     | Condição              | Exemplo de Valor         |
|--------|----------|-----------------------|--------------------------|
| CE1    | Válida   | String não vazia      | `"Dar remédio de pressão"` |
| CE2    | Inválida | Campo ausente/nulo    | `null` / omitido          |
| CE3    | Inválida | String vazia          | `""`                      |

### Campo: `data_hora_execucao`

| Classe | Tipo     | Condição                         | Exemplo de Valor            |
|--------|----------|----------------------------------|-----------------------------|
| CE4    | Válida   | Data/hora futura válida no ISO 8601 | `"2026-06-01T08:00:00Z"` |
| CE5    | Inválida | Formato incorreto                | `"01/06/2026 08:00"`        |
| CE6    | Inválida | Campo ausente                    | omitido                     |

### Campo: `antecedencia_min` (Análise de Valor Limite)

| Classe | Tipo     | Condição         | Valor AVL |
|--------|----------|------------------|-----------|
| CE7    | Válida   | Valor mínimo = 0 | `0`       |
| CE8    | Válida   | Valor típico     | `15`      |
| CE9    | Inválida | Valor negativo   | `-1`      |
| CE10   | Inválida | Não numérico     | `"quinze"`|

### Campo: `e_critica`

| Classe | Tipo     | Condição       | Valor   |
|--------|----------|----------------|---------|
| CE11   | Válida   | `true`         | `true`  |
| CE12   | Válida   | `false`        | `false` |
| CE13   | Inválida | Não booleano   | `"sim"` |

### Campo: `Authorization` (Bearer Token)

| Classe | Tipo     | Condição            | Situação                  |
|--------|----------|---------------------|---------------------------|
| CE14   | Válida   | Token JWT válido    | Token gerado no login      |
| CE15   | Inválida | Token ausente       | Header sem Authorization  |
| CE16   | Inválida | Token expirado/inválido | Token malformado       |

---

## Casos de Teste Derivados

| ID   | Classe(s) Coberta(s)     | Título do Caso de Teste                              | Resultado Esperado              |
|------|--------------------------|------------------------------------------------------|---------------------------------|
| CT01 | CE1, CE4, CE7, CE11, CE14 | Criar tarefa crítica com todos os campos válidos    | 201 Created + `tarefaId`        |
| CT02 | CE1, CE4, CE8, CE12, CE14 | Criar tarefa não crítica com antecedência padrão   | 201 Created + `tarefaId`        |
| CT03 | CE2, CE14                | Criar tarefa sem campo `titulo`                     | 400 Bad Request                 |
| CT04 | CE3, CE14                | Criar tarefa com `titulo` vazio                     | 400 Bad Request                 |
| CT05 | CE5, CE14                | Criar tarefa com `data_hora_execucao` em formato errado | 400 Bad Request             |
| CT06 | CE6, CE14                | Criar tarefa sem `data_hora_execucao`               | 400 Bad Request                 |
| CT07 | CE9, CE14                | Criar tarefa com `antecedencia_min` negativo (-1)  | 400 Bad Request                 |
| CT08 | CE10, CE14               | Criar tarefa com `antecedencia_min` como string    | 400 Bad Request                 |
| CT09 | CE13, CE14               | Criar tarefa com `e_critica` como string "sim"     | 400 Bad Request                 |
| CT10 | CE1, CE4, CE8, CE11, CE15 | Criar tarefa sem token de autenticação             | 401 Unauthorized                |
| CT11 | CE1, CE4, CE8, CE11, CE16 | Criar tarefa com token JWT inválido/expirado       | 401 Unauthorized                |
| CT12 | CE7, CE11, CE14          | Criar tarefa com `antecedencia_min` = 0 (limite mínimo) | 201 Created                |

---

## Dependências entre Testes (Pré-condições)

```
POST /auth/register  →  POST /auth/login  →  POST /grupos  →  POST /grupos/{id}/tarefas
```

O token JWT gerado no login é salvo na variável de ambiente `{{token_jwt}}` via script de teste do Postman e reutilizado nos endpoints subsequentes.

---

## Referências

- Collection Postman: `VoLembrar_postman_collection.json`
- Técnicas: Particionamento em Classes de Equivalência e Análise de Valor Limite (ISTQB Foundation Level)
