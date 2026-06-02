# Relatório de Execução — Teste de API 1: Enviar Convite

## Endpoint Testado

`POST /grupos/:grupoId/convites`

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

### CT01 — Convite gerado com sucesso

- **Resultado esperado:** `201` — Convite gerado com sucesso
- **Resultado obtido:** `201` — Convite gerado com sucesso
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**
```json
{
  "message": "Convite gerado com sucesso.",
  "token": "f47ac10b-58cc-4372-a567-0e02b2c3d479"
}
```

---

### CT02 — E-mail não informado

- **Resultado esperado:** `400` — E-mail do convidado obrigatório
- **Resultado obtido:** `400` — E-mail do convidado obrigatório
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**
```json
{
  "error": "E-mail do convidado obrigatório."
}
```

---

### CT03 — Sem autenticação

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

### CT04 — Usuário não membro do grupo

- **Resultado esperado:** `403` — Acesso negado. Você não é membro deste grupo
- **Resultado obtido:** `403` — Acesso negado. Você não é membro deste grupo
- **Status:** ✅ Aprovado

**Evidência (Response Body — Postman):**
```json
{
  "error": "Acesso negado. Você não é membro deste grupo."
}
```

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4 | 4 | 0 |

---

## Conclusão

Os testes executados apresentaram conformidade com o comportamento esperado do endpoint `POST /grupos/:grupoId/convites`, sem divergências entre o resultado obtido e o resultado esperado.
