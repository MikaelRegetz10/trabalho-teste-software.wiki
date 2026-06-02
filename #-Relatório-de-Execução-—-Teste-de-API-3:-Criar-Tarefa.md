## Endpoint Testado

`POST /grupos/:grupoId/tarefas`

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

### CT01 — Tarefa criada com sucesso

- **Resultado esperado:** `201` — Tarefa criada com sucesso
- **Resultado obtido:** `201` — Tarefa criada com sucesso
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**
```json
{
  "message": "Tarefa criada com sucesso.",
  "tarefaId": "b3c4d5e6-f7a8-9012-bcde-f34567890abc"
}
```

---

### CT02 — Campos obrigatórios ausentes

- **Resultado esperado:** `400` — Campos obrigatórios ausentes
- **Resultado obtido:** `400` — Campos obrigatórios ausentes
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**
```json
{
  "error": "Campos obrigatórios ausentes."
}
```

---

### CT03 — Antecedência mínima inválida

- **Resultado esperado:** `400` — Antecedência mínima deve ser de pelo menos 1 minuto
- **Resultado obtido:** `400` — Antecedência mínima deve ser de pelo menos 1 minuto
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**
```json
{
  "error": "Antecedência mínima deve ser de pelo menos 1 minuto."
}
```

---

### CT04 — Responsável não pertence ao grupo

- **Resultado esperado:** `400` — O responsável pela tarefa deve pertencer ao grupo familiar
- **Resultado obtido:** `400` — O responsável pela tarefa deve pertencer ao grupo familiar
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**
```json
{
  "error": "O responsável pela tarefa deve pertencer ao grupo familiar."
}
```

---

### CT05 — Sem autenticação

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
| 5 | 5 | 0 |

---

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `POST /grupos/:grupoId/tarefas`, sem divergências entre o resultado obtido e o resultado esperado.
