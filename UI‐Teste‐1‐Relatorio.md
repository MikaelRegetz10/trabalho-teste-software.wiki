# Relatório de Execução — Teste de UI 1: Tela de Envio de Convite

## Interface Testada

Página `/membros` — Modal "Convidar familiar"

---

## Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | `http://localhost:5173/membros` |
| Data de execução | 01/06/2026 |

---

## Comando de Execução

```bash
robot enviar_convite.robot
```

---

## Casos de Teste e Evidências

### CT01 — E-mail vazio

- **Resultado esperado:** Modal permanece aberto sem exibir link de convite
- **Resultado obtido:** Modal permanece aberto sem exibir link de convite
- **Status:** ✅ Aprovado

---

### CT02 — E-mail inválido

- **Resultado esperado:** Modal permanece aberto sem exibir link de convite
- **Resultado obtido:** Modal permanece aberto sem exibir link de convite
- **Status:** ✅ Aprovado

---

### CT03 — E-mail válido

- **Resultado esperado:** Link de convite exibido com botão "Copiar"
- **Resultado obtido:** Link de convite exibido com botão "Copiar"
- **Status:** ✅ Aprovado

---

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
|---------|-----------|------|
| `report.html` | Resumo executivo da execução dos testes | [Abrir report.html](../tests/results/enviar_convite/report.html) |
| `log.html` | Log detalhado da execução dos testes | [Abrir log.html](../tests/results/enviar_convite/log.html) |
| `output.xml` | Resultado bruto da execução dos testes | [Abrir output.xml](../tests/results/enviar_convite/output.xml) |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 3 | 3 | 0 |

---

## Conclusão

Os testes automatizados da tela de envio de convite para familiar apresentaram conformidade com o comportamento esperado, validando corretamente os cenários de e-mail vazio, e-mail inválido e e-mail válido.
