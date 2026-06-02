# Modelagem — Teste de UI 1: Tela de Envio de Convite para Familiar

## Interface Testada

Página `/membros` — Modal "Convidar familiar"

---

## Técnica: Particionamento de Equivalência

### Campo analisado: campo de e-mail do modal de convite

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | E-mail vazio | Campo enviado sem valor | Formulário não é submetido (validação HTML nativa — `required`) |
| P2 | E-mail em formato inválido | Texto sem `@` ou domínio incompleto | Formulário não é submetido (validação HTML nativa — `type="email"`) |
| P3 | E-mail válido | E-mail com formato correto | Link de convite é exibido na tela |

---

## Casos de Teste Derivados

### CT01 — Partição P1: E-mail vazio

| Campo | Valor |
|-------|-------|
| E-mail | *(vazio)* |

**Resultado esperado:** O botão "Gerar convite" não submete o formulário. O campo exibe indicação de obrigatoriedade.

---

### CT02 — Partição P2: E-mail inválido

| Campo | Valor |
|-------|-------|
| E-mail | `familiaremailcom` |

**Resultado esperado:** O botão "Gerar convite" não submete o formulário. O navegador exibe validação de formato inválido.

---

### CT03 — Partição P3: E-mail válido

| Campo | Valor |
|-------|-------|
| E-mail | `familiar@email.com` |

**Resultado esperado:** O link do convite é exibido na tela com o botão "Copiar".
