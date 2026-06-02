# Modelagem — Teste de UI 2: Tela de Aceite de Convite

## Interface Testada

Página `/convite/:token`

---

## Técnica: Tabela de Decisão

### Interface

A tela exibe três estados distintos conforme o status do convite:
1. **Carregando** — enquanto a requisição é processada
2. **Convite expirado** — quando `data.expirado === true`
3. **Convite válido** — com botões "Aceitar convite" e "Recusar"

### Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 |
|------------------|------|------|------|
| Token existe e convite está pendente | N | S | S |
| Convite está expirado | — | S | N |
| **Resultado esperado** | **Tela de convite não encontrado (404)** | **Mensagem de convite expirado** | **Botões "Aceitar" e "Recusar" visíveis** |

---

## Casos de Teste Derivados

### CT01 — Token inválido / convite não encontrado

| Campo | Valor |
|-------|-------|
| URL | `/convite/token-invalido-000` |

**Resultado esperado:** Página exibe estado de erro ou redireciona — os botões de aceitar/recusar não são exibidos.

---

### CT02 — Convite expirado

| Campo | Valor |
|-------|-------|
| URL | `/convite/<token_expirado>` |

**Resultado esperado:** Página exibe ícone de alerta e a mensagem "Convite expirado" com orientação para solicitar novo link.

---

### CT03 — Convite válido e pendente

| Campo | Valor |
|-------|-------|
| URL | `/convite/<token_pendente>` |

**Resultado esperado:** Página exibe o nome do grupo, nome do idoso e os botões "Aceitar convite" e "Recusar".
