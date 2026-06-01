# Modelagem do Teste de API — Conclusão de Tarefa

**Endpoint:** `PATCH /tarefas/{id}/concluir`

## Técnica Aplicada: Análise de Valor de Fronteira

O endpoint altera o status de uma tarefa de "Pendente" para "Concluída" (RF3). As fronteiras relevantes estão no identificador da tarefa e no estado atual dela.

---

### Análise de Valor de Fronteira — Parâmetro: {id}

| Índice | Valor               | Descrição                                   | Resultado Esperado          |
|--------|---------------------|---------------------------------------------|-----------------------------|
| F1     | ID válido existente | Tarefa pendente pertencente ao grupo        | Tarefa marcada como concluída|
| F2     | ID inexistente      | ID formatado corretamente mas não encontrado| Tarefa não encontrada        |
| F3     | ID de outra família | ID válido mas de outro grupo familiar       | Acesso negado                |

### Análise de Valor de Fronteira — Estado da Tarefa

| Índice | Estado          | Descrição                          | Resultado Esperado            |
|--------|-----------------|------------------------------------|-------------------------------|
| F4     | Pendente        | Estado válido para ser concluído   | Tarefa marcada como concluída |
| F5     | Já concluída    | Tentativa de concluir novamente    | Tarefa já foi concluída       |

---

### Casos de Teste Derivados

**CT01 — Concluir tarefa pendente com sucesso (F1 + F4)**

- Método: `PATCH`
- URL: `/tarefas/tarefa01/concluir`
- Header: `Authorization: Bearer {token_valido}`
- Body: sem body necessário

Resultado esperado: `200 — Tarefa marcada como concluída`

---

**CT02 — ID de tarefa inexistente (F2)**

- Método: `PATCH`
- URL: `/tarefas/id_que_nao_existe/concluir`
- Header: `Authorization: Bearer {token_valido}`

Resultado esperado: `404 — Tarefa não encontrada`

---

**CT03 — Tarefa de outro grupo familiar (F3)**

- Método: `PATCH`
- URL: `/tarefas/tarefa_outro_grupo/concluir`
- Header: `Authorization: Bearer {token_valido}`

Resultado esperado: `403 — Acesso negado`

---

**CT04 — Tarefa já concluída (F5)**

- Método: `PATCH`
- URL: `/tarefas/tarefa01/concluir`
- Header: `Authorization: Bearer {token_valido}` (executar após CT01)

Resultado esperado: `409 — Tarefa já foi concluída`

---

**CT05 — Sem token de autenticação**

- Método: `PATCH`
- URL: `/tarefas/tarefa01/concluir`
- Header: sem Authorization

Resultado esperado: `401 — Não autorizado`