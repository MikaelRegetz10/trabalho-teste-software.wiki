# Relatório de Execução — Teste de API 2: Aceitar Convite

## Endpoint Testado

`POST /convites/:token/aceitar`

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

### CT01 — Aceite bem-sucedido

- **Resultado esperado:** `200` — Convite aceito com sucesso
- **Resultado obtido:** `200` — Convite aceito com sucesso
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**
```json
{
  "message": "Convite aceito com sucesso. Você agora faz parte do grupo!"
}
```

---

### CT02 — Token de convite inexistente

- **Resultado esperado:** `404` — Convite não encontrado
- **Resultado obtido:** `404` — Convite não encontrado
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**
```json
{
  "error": "Convite não encontrado."
}
```

---

### CT03 — Convite não pendente

- **Resultado esperado:** `400` — Este convite não está mais pendente
- **Resultado obtido:** `400` — Este convite não está mais pendente
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**
```json
{
  "error": "Este convite não está mais pendente (Status: aceito)."
}
```

---

### CT04 — Usuário já é membro do grupo

- **Resultado esperado:** `409` — Você já é membro deste grupo
- **Resultado obtido:** `409` — Você já é membro deste grupo
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**
```json
{
  "error": "Você já é membro deste grupo."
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

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `POST /convites/:token/aceitar`, sem divergências entre o resultado obtido e o resultado esperado.
