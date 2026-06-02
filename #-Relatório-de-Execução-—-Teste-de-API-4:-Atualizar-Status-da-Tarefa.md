## Endpoint Testado

`PATCH /tarefas/:tarefaId/status`

---

## Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | `http://localhost:3001` |
| Data de execução | 01/06/2026 |

---

## Casos de Teste e Evidências

### CT01 — Status alterado com sucesso para "concluida"

- **Resultado esperado:** `200` — Status alterado com sucesso para concluida
- **Resultado obtido:** `200` — Status alterado com sucesso para concluida
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**
```json
{
  "message": "Status alterado com sucesso para concluida."
}
```

---

### CT02 — Status inválido

- **Resultado esperado:** `400` — Status informado é inválido
- **Resultado obtido:** `400` — Status informado é inválido
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**
```json
{
  "error": "Status informado é inválido."
}
```

---

### CT03 — Tarefa não encontrada

- **Resultado esperado:** `404` — Tarefa inexistente
- **Resultado obtido:** `404` — Tarefa inexistente
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**
```json
{
  "error": "Tarefa inexistente."
}
```

---

### CT04 — Sem autenticação

- **Resultado esperado:** `401` — Token não fornecido ou mal formatado
- **Resultado obtido:** `401` — Token não fornecido ou mal formatado
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**
```json
{
  "error": "Token não fornecido ou mal formatado."
}
```

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4 | 4 | 0 |

---

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `PATCH /tarefas/:tarefaId/status`, sem divergências entre o resultado obtido e o resultado esperado.
