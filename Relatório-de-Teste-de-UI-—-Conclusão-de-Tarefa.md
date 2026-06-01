# Relatório de Teste de Interface — Conclusão de Tarefa

## Ambiente de Testes
| Item              | Valor                              |
|-------------------|------------------------------------|
| Ferramenta        | Robot Framework + SeleniumLibrary  |
| Navegador         | Google Chrome                      |
| Ambiente          | Local (localhost)                  |
| URL               | http://localhost:3000/tarefas      |
| Data de execução  | 01/06/2026                         |

## Comando de execução utilizado
```bash
robot tests/ui/concluir_tarefa.robot
```

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado                              | Resultado Obtido                               | Status      |
|---------------|-------------------------------------------------|------------------------------------------------|-------------|
| CT01          | Status muda para "Concluída" + mensagem de confirmação | Status muda para "Concluída" + mensagem de confirmação | ✅ Aprovado |
| CT02          | Botão "Marcar como Concluída" não disponível    | Botão "Marcar como Concluída" não disponível   | ✅ Aprovado |

---

## Arquivos de Evidência da Execução

| Arquivo      | Descrição                            | Link                                              |
|--------------|--------------------------------------|---------------------------------------------------|
| report.html  | Resumo executivo da execução         | [Abrir report.html](../tests/ui/results/concluir_tarefa/report.html) |
| log.html     | Log detalhado da execução            | [Abrir log.html](../tests/ui/results/concluir_tarefa/log.html)       |
| output.xml   | Resultado bruto da execução          | [Abrir output.xml](../tests/ui/results/concluir_tarefa/output.xml)   |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 2               | 2         | 0          |

## Conclusão
Os testes cobriram as partições de equivalência da tela de conclusão de tarefa. O sistema respondeu corretamente ao fluxo de sucesso e impediu a exibição do botão para tarefas já finalizadas, em conformidade com RF3.
