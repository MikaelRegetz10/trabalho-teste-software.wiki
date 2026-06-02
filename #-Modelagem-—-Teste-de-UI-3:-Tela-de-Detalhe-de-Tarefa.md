## Interface Testada

Página `/dashboard` — Modal de detalhe de tarefa

---

## Técnica: Tabela de Decisão

### Interface

O modal de detalhe de tarefa exibe comportamentos distintos conforme o tipo e o estado da tarefa:

1. **Tarefa comum pendente** — exibe título, histórico e botões de ação (Concluir, Cancelar, Editar)
2. **Tarefa crítica pendente** — exibe badge "crítica" além dos elementos padrão
3. **Confirmação de ação** — modal secundário ao clicar em "Concluir"

### Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 | CT06 |
|------------------|------|------|------|------|------|------|
| Tarefa está listada no dashboard | S | S | — | S | S | S |
| Tarefa é do tipo crítica | N | N | S | N | N | N |
| Usuário clica no card | S | S | S | S | S | S |
| Usuário clica em "Concluir" | N | N | N | N | S | S |
| Usuário clica em "Voltar" no modal de confirmação | N | N | N | N | N | S |
| **Resultado esperado** | **Modal aberto com título** | **Histórico visível com ao menos 1 item** | **Badge "crítica" visível** | **Botões Concluir, Cancelar e Editar visíveis** | **Modal de confirmação exibido** | **Modal de detalhe ainda visível; confirmação fechada** |

---

## Casos de Teste Derivados

### CT01 — Abertura do modal de detalhe

| Campo | Valor |
|-------|-------|
| Ação | Clicar em qualquer card de tarefa no dashboard |

**Resultado esperado:** O modal de detalhe é aberto e exibe o título da tarefa (não vazio).

---

### CT02 — Histórico visível no modal

| Campo | Valor |
|-------|-------|
| Ação | Clicar em qualquer card de tarefa no dashboard |

**Resultado esperado:** A seção "Histórico" é exibida com pelo menos um item na lista.

---

### CT03 — Badge "crítica" para tarefas críticas

| Campo | Valor |
|-------|-------|
| Ação | Clicar em um card de tarefa marcada como crítica |

**Resultado esperado:** O modal exibe o badge "crítica" visível.

---

### CT04 — Botões de ação para tarefa pendente

| Campo | Valor |
|-------|-------|
| Ação | Clicar em qualquer card de tarefa pendente |

**Resultado esperado:** Os botões "Concluir", "Cancelar" e "Editar tarefa" estão visíveis no modal.

---

### CT05 — Modal de confirmação ao clicar em "Concluir"

| Campo | Valor |
|-------|-------|
| Ação | Clicar em um card de tarefa pendente e depois em "Concluir" |

**Resultado esperado:** Um modal de confirmação é exibido sobre o modal de detalhe.

---

### CT06 — Retorno ao modal de detalhe ao clicar em "Voltar"

| Campo | Valor |
|-------|-------|
| Ação | Clicar em "Concluir" e depois em "Voltar" no modal de confirmação |

**Resultado esperado:** O modal de confirmação é fechado e o modal de detalhe permanece visível.
