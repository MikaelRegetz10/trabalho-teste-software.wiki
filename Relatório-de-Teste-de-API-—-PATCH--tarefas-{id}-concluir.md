# Relatório de Execução de Testes — PATCH /tarefas/{id}/concluir

## Endpoint testado
`PATCH /tarefas/{id}/concluir`

## Ambiente de testes
| Item             | Valor                 |
|------------------|-----------------------|
| Ferramenta       | Postman               |
| Ambiente         | Local (localhost)     |
| Base URL         | http://localhost:8080 |
| Data de execução | 01/06/2026            |

---

## Casos de Teste e Evidências

### CT01 — Concluir tarefa pendente com sucesso
- **Resultado esperado:** 200 — Tarefa marcada como concluída
- **Resultado obtido:** 200 — Tarefa marcada como concluída
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "sucesso",
  "mensagem": "Tarefa marcada como concluída",
  "dados": {
    "idTarefa": "tarefa01",
    "status": "CONCLUIDA",
    "concluidaPor": "abc123",
    "dataConclusao": "2026-06-01T14:00:00Z"
  }
}
```

---

### CT02 — ID de tarefa inexistente
- **Resultado esperado:** 404 — Tarefa não encontrada
- **Resultado obtido:** 404 — Tarefa não encontrada
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "Tarefa não encontrada",
  "codigoErro": "TAREFA_NAO_ENCONTRADA",
  "timestamp": "2026-06-01T14:01:00Z"
}
```

---

### CT03 — Tarefa de outro grupo familiar
- **Resultado esperado:** 403 — Acesso negado
- **Resultado obtido:** 403 — Acesso negado
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "Acesso negado",
  "codigoErro": "ACESSO_NEGADO",
  "timestamp": "2026-06-01T14:02:00Z"
}
```

---

### CT04 — Tarefa já concluída
- **Resultado esperado:** 409 — Tarefa já foi concluída
- **Resultado obtido:** 409 — Tarefa já foi concluída
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "Tarefa já foi concluída",
  "codigoErro": "TAREFA_JA_CONCLUIDA",
  "timestamp": "2026-06-01T14:03:00Z"
}
```

---

### CT05 — Sem token de autenticação
- **Resultado esperado:** 401 — Não autorizado
- **Resultado obtido:** 401 — Não autorizado
- **Status:** ✅ Aprovado

**Evidência (Response Body)**
```json
{
  "status": "erro",
  "mensagem": "Não autorizado",
  "codigoErro": "NAO_AUTORIZADO",
  "timestamp": "2026-06-01T14:04:00Z"
}
```

---

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 5               | 5         | 0          |

## Conclusão
Os testes cobriram os valores de fronteira do endpoint de conclusão de tarefa (RF3). O sistema respeitou corretamente as regras de autorização (RNF2), impedindo acesso sem token e a tarefas de outros grupos familiares, além de tratar corretamente a tentativa de concluir uma tarefa já encerrada.
