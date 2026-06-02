## Endpoint Testado

`DELETE /tarefas/{id}`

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
| CT01 | Exclusão pelo criador da tarefa | 200 OK ou 204 No Content | 204 No Content | ✅ PASSOU |
| CT02 | Token ausente | 401 Unauthorized | 401 Unauthorized | ✅ PASSOU |
| CT03 | ID de tarefa inexistente | 404 Not Found | 404 Not Found | ✅ PASSOU |
| CT04 | Membro sem permissão (RN08) | 403 Forbidden | 403 Forbidden | ✅ PASSOU |
| CT05 | Exclusão pelo admin do grupo | 200 OK ou 204 No Content | 204 No Content | ✅ PASSOU |

**Total: 5 casos de teste | ✅ 5 aprovados | ❌ 0 reprovados**

---

## Evidências

### CT01 — 204 No Content (Exclusão pelo criador)

```
Status: 204 No Content
Body: (sem corpo)
Testes: 2/2 aprovados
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
  "erro": "Apenas o criador da tarefa ou um administrador do grupo pode excluir esta tarefa."
}
```

### CT05 — 204 No Content (Exclusão pelo admin)

```
Status: 204 No Content
Body: (sem corpo)
Testes: 1/1 aprovados
```

## Conclusão

Todos os casos de teste do endpoint `DELETE /tarefas/{id}` foram executados com sucesso. A **RN08** foi corretamente aplicada pelo sistema no CT04, bloqueando a exclusão por usuário sem permissão com resposta 403. Os cenários de criador (CT01) e administrador (CT05) resultaram em exclusão bem-sucedida com código 204. Nenhuma divergência foi encontrada entre os resultados esperados e os resultados obtidos.
