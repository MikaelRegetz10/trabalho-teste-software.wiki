## Configuração da Collection

| Item | Valor |
|---|---|
| Método | `DELETE` |
| URL | `{{baseUrl}}/tarefas/{{tarefaId}}` |
| Base URL (variável de ambiente) | `http://localhost:3000` |
| Token (variável de ambiente) | `{{token}}` |

## Cabeçalhos (Headers)

| Key | Value |
|---|---|
| `Authorization` | `Bearer {{token}}` |

## Body

Nenhum — `DELETE` não requer body.

## Estratégia de Execução por Caso de Teste

> Para cada CT, ajuste as variáveis de ambiente antes de executar:

| CT | Configuração necessária |
|---|---|
| CT01 | `tarefaId` = ID de tarefa criada pelo próprio usuário logado; token = token do criador |
| CT02 | Remover o header `Authorization` |
| CT03 | `tarefaId` = `99999` (ID inexistente) |
| CT04 | Token = token de usuário membro comum (não criador, não admin) |
| CT05 | Token = token de admin do grupo familiar |

---

## Caso de Teste 01 — Exclusão pelo criador da tarefa

**Configuração:** Token válido do criador; `tarefaId` existente.

**Testes (aba Tests):**
```javascript
pm.test("CT01 - Status 200 ou 204 para exclusão pelo criador", function () {
    pm.expect(pm.response.code).to.be.oneOf([200, 204]);
});

pm.test("CT01 - Verificar mensagem de exclusão (se status 200)", function () {
    if (pm.response.code === 200) {
        const json = pm.response.json();
        pm.expect(json.mensagem).to.include("excluída");
    }
});
```

---

## Caso de Teste 02 — Token ausente

**Configuração:** Remover o header `Authorization`.

**Testes (aba Tests):**
```javascript
pm.test("CT02 - Status 401 sem token de autenticação", function () {
    pm.response.to.have.status(401);
});
```

---

## Caso de Teste 03 — Tarefa inexistente

**Configuração:** `tarefaId = 99999`.

**Testes (aba Tests):**
```javascript
pm.test("CT03 - Status 404 para ID inexistente", function () {
    pm.response.to.have.status(404);
});
```

---

## Caso de Teste 04 — Usuário sem permissão (RN08)

**Configuração:** Token de membro comum sem permissão de exclusão.

**Testes (aba Tests):**
```javascript
pm.test("CT04 - Status 403 para membro sem permissão (RN08)", function () {
    pm.response.to.have.status(403);
});

pm.test("CT04 - Mensagem de erro mencionando permissão", function () {
    const json = pm.response.json();
    pm.expect(json.erro).to.include("permissão");
});
```

---

## Caso de Teste 05 — Admin do grupo

**Configuração:** Token de administrador do grupo familiar.

**Testes (aba Tests):**
```javascript
pm.test("CT05 - Status 200 ou 204 para admin do grupo", function () {
    pm.expect(pm.response.code).to.be.oneOf([200, 204]);
});
```
