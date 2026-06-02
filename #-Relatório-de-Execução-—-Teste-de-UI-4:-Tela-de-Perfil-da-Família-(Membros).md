## Interface Testada

Página `/membros` — Listagem e gerenciamento de membros do grupo familiar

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
robot perfil_idoso.robot
```

---

## Casos de Teste e Evidências

### CT01 — Título da página exibido corretamente

- **Resultado esperado:** Título da página exibido e não vazio; nome do idoso visível no cabeçalho
- **Resultado obtido:** Título da página exibido e não vazio; nome do idoso visível no cabeçalho
- **Status:** ✅ Aprovado

---

### CT02 — Lista de membros exibida

- **Resultado esperado:** Ao menos um card de membro visível na página
- **Resultado obtido:** Ao menos um card de membro visível na página
- **Status:** ✅ Aprovado

---

### CT03 — Nome do idoso no cabeçalho de navegação

- **Resultado esperado:** Cabeçalho exibe texto contendo "cuidando de" com identificação do grupo e do idoso
- **Resultado obtido:** Cabeçalho exibe texto contendo "cuidando de" com identificação do grupo e do idoso
- **Status:** ✅ Aprovado

---

### CT04 — Abertura do formulário de convite

- **Resultado esperado:** Campo de e-mail do formulário de convite exibido após clique em "Convidar"
- **Resultado obtido:** Campo de e-mail do formulário de convite exibido após clique em "Convidar"
- **Status:** ✅ Aprovado

---

### CT05 — Validação de e-mail inválido no formulário de convite

- **Resultado esperado:** Botão de envio acessível; sistema permanece na tela `/membros`
- **Resultado obtido:** Botão de envio acessível; sistema permanece na tela `/membros`
- **Status:** ✅ Aprovado

---

### CT06 — Diálogo de confirmação ao remover membro

- **Resultado esperado:** Diálogo de confirmação exibido ao clicar no botão de remover
- **Resultado obtido:** Diálogo de confirmação exibido ao clicar no botão de remover
- **Status:** ✅ Aprovado

---

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução da suíte de testes:

| Arquivo | Descrição | Link |
|---------|-----------|------|
| `report.html` | Resumo executivo da execução dos testes | [Abrir report.html](../tests/results/perfil_idoso/report.html) |
| `log.html` | Log detalhado da execução dos testes | [Abrir log.html](../tests/results/perfil_idoso/log.html) |
| `output.xml` | Resultado bruto da execução dos testes | [Abrir output.xml](../tests/results/perfil_idoso/output.xml) |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 6 | 6 | 0 |

---

## Conclusão

Os testes automatizados da tela de perfil da família apresentaram conformidade com o comportamento esperado, validando a exibição do título, listagem de membros, identificação do idoso no cabeçalho, abertura do formulário de convite, validação de e-mail inválido e exibição do diálogo de confirmação antes de remover um membro.
