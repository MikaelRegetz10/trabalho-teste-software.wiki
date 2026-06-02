## Configuração da Collection

| Item | Valor |
|---|---|
| Método | `PUT` |
| URL | `{{baseUrl}}/tarefas/{{tarefaId}}` |
| Base URL (variável de ambiente) | `http://localhost:3000` |
| Token (variável de ambiente) | `{{token}}` |

## Cabeçalhos (Headers)

| Key | Value |
|---|---|
| `Authorization` | `Bearer {{token}}` |
| `Content-Type` | `application/json` |

## Body padrão (raw / JSON)

```json
{
  "titulo": "Dar remédio às 14h",
  "descricao": "Losartana 50mg",
  "dataHora": "2025-06-10T14:00:00",
  "recorrencia": "diaria"
}
```

---

## Caso de Teste 01 — Atualização bem-sucedida

**Configuração:** Token válido do criador da tarefa; `tarefaId` existente no banco.

**Body:**
```json
{
  "titulo": "Dar remédio às 14h",
  "descricao": "Losartana 50mg",
  "dataHora": "2025-06-10T14:00:00",
  "recorrencia": "diaria"
}
```

**Testes (aba Tests):**
```javascript
pm.test("CT01 - Status 200 OK", function () {
    pm.response.to.have.status(200);
});

pm.test("CT01 - Resposta contém o campo 'titulo' atualizado", function () {
    const json = pm.response.json();
    pm.expect(json).to.have.property("titulo");
    pm.expect(json.titulo).to.eql("Dar remédio às 14h");
});

pm.test("CT01 - Resposta contém campo 'atualizadoEm'", function () {
    const json = pm.response.json();
    pm.expect(json).to.have.property("atualizadoEm");
});
```

---

## Caso de Teste 02 — Token ausente

**Configuração:** Remover o header `Authorization` antes de executar.

**Body:**
```json
{
  "titulo": "Dar remédio às 14h"
}
```

**Testes (aba Tests):**
```javascript
pm.test("CT02 - Status 401 sem token", function () {
    pm.response.to.have.status(401);
});
```

---

## Caso de Teste 03 — Tarefa inexistente

**Configuração:** Setar `tarefaId = 99999` (ID inexistente no banco).

**Body:**
```json
{
  "titulo": "Dar remédio às 14h"
}
```

**Testes (aba Tests):**
```javascript
pm.test("CT03 - Status 404 para tarefa inexistente", function () {
    pm.response.to.have.status(404);
});
```

---

## Caso de Teste 04 — Usuário sem permissão (RN08)

**Configuração:** Usar token de usuário membro comum (não é o criador da tarefa e não é admin).

**Body:**
```json
{
  "titulo": "Dar remédio às 14h"
}
```

**Testes (aba Tests):**
```javascript
pm.test("CT04 - Status 403 para usuário sem permissão (RN08)", function () {
    pm.response.to.have.status(403);
});

pm.test("CT04 - Mensagem de erro de permissão", function () {
    const json = pm.response.json();
    pm.expect(json.erro).to.include("permissão");
});
```

---

## Caso de Teste 05 — Campo obrigatório ausente

**Configuração:** Remover o campo `titulo` do body.

**Body:**
```json
{
  "descricao": "Losartana 50mg"
}
```

**Testes (aba Tests):**
```javascript
pm.test("CT05 - Status 422 sem campo titulo", function () {
    pm.response.to.have.status(422);
});
```
