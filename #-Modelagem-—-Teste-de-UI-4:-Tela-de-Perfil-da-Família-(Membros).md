## Interface Testada

Página `/membros` — Listagem e gerenciamento de membros do grupo familiar

---

## Técnica: Particionamento de Equivalência

### Campos e elementos analisados

#### 1. Campo de e-mail do formulário de convite

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | E-mail inválido | Texto sem formato de e-mail válido | Formulário não é submetido; sistema não navega para outra tela |
| P2 | E-mail válido | E-mail com formato correto | Convite gerado ou link exibido |

#### 2. Lista de membros

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P3 | Lista com membros | Ao menos um card de membro listado | Cards visíveis na página |
| P4 | Membro removível | Card com botão de remoção disponível | Diálogo de confirmação exibido ao clicar em remover |

---

## Casos de Teste Derivados

### CT01 — Título da página exibido corretamente

| Campo | Valor |
|-------|-------|
| Ação | Acessar a aba Família via navegação lateral |

**Resultado esperado:** O título da página é exibido e não está vazio. O nome do idoso aparece no cabeçalho do sistema.

---

### CT02 — Lista de membros exibida

| Campo | Valor |
|-------|-------|
| Ação | Acessar a aba Família |

**Resultado esperado:** A lista de membros contém ao menos um card visível. (Partição P3)

---

### CT03 — Nome do idoso no cabeçalho de navegação

| Campo | Valor |
|-------|-------|
| Ação | Acessar a aba Família |

**Resultado esperado:** O cabeçalho exibe o texto "cuidando de" com a identificação do grupo e do idoso.

---

### CT04 — Abertura do formulário de convite

| Campo | Valor |
|-------|-------|
| Ação | Clicar no botão "Convidar" |

**Resultado esperado:** O campo de e-mail do formulário de convite é exibido.

---

### CT05 — Validação de e-mail inválido no formulário de convite

| Campo | Valor |
|-------|-------|
| E-mail | `email-invalido` |

**Resultado esperado:** O botão de envio permanece acessível e o sistema não navega para outra tela. (Partição P1)

---

### CT06 — Diálogo de confirmação ao remover membro

| Campo | Valor |
|-------|-------|
| Ação | Clicar no botão de remover de um card de membro |

**Resultado esperado:** Um diálogo de confirmação é exibido antes de executar a remoção. (Partição P4)
