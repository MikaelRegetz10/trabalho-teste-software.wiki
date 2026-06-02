# Relatório de Execução — Teste de UI 2: Tela de Aceite de Convite

## Interface Testada

Página `/convite/:token`

---

## Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL base | `http://localhost:5173/convite` |
| Data de execução | 01/06/2026 |

---

## Comando de Execução

```bash
robot aceitar_convite.robot
```

---

## Casos de Teste e Evidências

### CT01 — Token inválido

- **Resultado esperado:** Botões de aceitar e recusar não são exibidos
- **Resultado obtido:** Botões de aceitar e recusar não são exibidos
- **Status:** ✅ Aprovado

---

### CT02 — Convite expirado

- **Resultado esperado:** Mensagem "Convite expirado" exibida na tela
- **Resultado obtido:** Mensagem "Convite expirado" exibida na tela
- **Status:** ✅ Aprovado

---

### CT03 — Convite válido e pendente

- **Resultado esperado:** Botões "Aceitar convite" e "Recusar" visíveis
- **Resultado obtido:** Botões "Aceitar convite" e "Recusar" visíveis
- **Status:** ✅ Aprovado

---

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
|---------|-----------|------|
| `report.html` | Resumo executivo da execução dos testes | [Abrir report.html](../tests/results/aceitar_convite/report.html) |
| `log.html` | Log detalhado da execução dos testes | [Abrir log.html](../tests/results/aceitar_convite/log.html) |
| `output.xml` | Resultado bruto da execução dos testes | [Abrir output.xml](../tests/results/aceitar_convite/output.xml) |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 3 | 3 | 0 |

---

## Conclusão

Os testes automatizados da tela de aceite de convite apresentaram conformidade com o comportamento esperado, validando corretamente os três estados possíveis da página: token inválido, convite expirado e convite válido com ações disponíveis.
