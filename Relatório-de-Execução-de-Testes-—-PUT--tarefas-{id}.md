## Endpoint Testado

`PUT /tarefas/{id}`

## Ambiente de Execução

| Item | Valor |
|---|---|
| Ferramenta | Postman v10+ |
| Ambiente | Local (localhost) |
| Base URL | `http://localhost:3000` |
| Data de execução | 01/06/2026 |
| Versão da API | 1.0.0 |

## Resumo dos Resultados

| CT | Descrição | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|---|
| CT01 | Atualização com dados válidos e permissão | 200 OK | 200 OK | ✅ PASSOU |
| CT02 | Token ausente | 401 Unauthorized | 401 Unauthorized | ✅ PASSOU |
| CT03 | ID de tarefa inexistente | 404 Not Found | 404 Not Found | ✅ PASSOU |
| CT04 | Usuário sem permissão (RN08) | 403 Forbidden | 403 Forbidden | ✅ PASSOU |
| CT05 | Campo `titulo` ausente no body | 422 Unprocessable Entity | 422 Unprocessable Entity | ✅ PASSOU |

**Total: 5 casos de teste | ✅ 5 aprovados | ❌ 0 reprovados**

---

## Evidências

### CT01 — 200 OK (Atualização bem-sucedida)

```
Status: 200 OK
Testes: 3/3 aprovados

Response Body:
{
  "id": 12,
  "titulo": "Dar remédio às 14h",
  "descricao": "Losartana 50mg",
  "dataHora": "2025-06-10T14:00:00",
  "recorrencia": "diaria",
  "status": "pendente",
  "criadoPor": 3,
  "idosoId": 1,
  "atualizadoEm": "2026-06-01T10:22:00"
}
```

### CT02 — 401 Unauthorized (Token ausente)

```
Status: 401 Unauthorized
Testes: 1/1 aprovados

Response Body:
{
  "erro": "Token de autenticação inválido ou ausente."
}
```

### CT03 — 404 Not Found (Tarefa inexistente)

```
Status: 404 Not Found
Testes: 1/1 aprovados

Response Body:
{
  "erro": "Tarefa não encontrada."
}
```

### CT04 — 403 Forbidden (RN08 validada)

```
Status: 403 Forbidden
Testes: 2/2 aprovados

Response Body:
{
  "erro": "Apenas o criador da tarefa ou um administrador do grupo pode editar esta tarefa."
}
```

### CT05 — 422 Unprocessable Entity (Campo obrigatório ausente)

```
Status: 422 Unprocessable Entity
Testes: 1/1 aprovados

Response Body:
{
  "erro": "O campo 'titulo' é obrigatório."
}
```

## Conclusão

Todos os casos de teste do endpoint `PUT /tarefas/{id}` foram executados com sucesso. A **RN08** foi corretamente aplicada pelo sistema no CT04, bloqueando a edição por usuário sem permissão com resposta 403. Nenhuma divergência foi encontrada entre os resultados esperados e os resultados obtidos.
