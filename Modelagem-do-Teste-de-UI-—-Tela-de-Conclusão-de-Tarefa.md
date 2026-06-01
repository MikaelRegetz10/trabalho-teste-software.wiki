# Modelagem do Teste de Interface — Conclusão de Tarefa

## Técnica Aplicada: Particionamento de Equivalência

### Interface testada
Tela de detalhes de tarefa do VôLembrar, com o botão "Marcar como Concluída" disponível para tarefas com status Pendente.

---

### Partições de Equivalência

| Índice | Partição                          | Descrição                                         | Resultado Esperado             |
|--------|-----------------------------------|---------------------------------------------------|--------------------------------|
| P1     | Tarefa pendente — usuário do grupo| Tarefa acessível e ainda não concluída            | Tarefa marcada como concluída  |
| P2     | Tarefa já concluída               | Botão deve estar desabilitado ou ausente          | Botão indisponível             |
| P3     | Usuário não pertence ao grupo     | Não deve visualizar o botão de conclusão          | Botão não exibido              |

---

### Casos de Teste Derivados

**CT01 — Concluir tarefa pendente com sucesso (P1)**

| Pré-condição     | Usuário logado, pertencente ao grupo familiar, tarefa com status Pendente |
|------------------|---------------------------------------------------------------------------|
| Ação             | Clicar em "Marcar como Concluída"                                         |
| Resultado esperado | Status muda para "Concluída" e mensagem de confirmação é exibida        |

---

**CT02 — Tarefa já concluída (P2)**

| Pré-condição     | Tarefa com status Concluída                    |
|------------------|------------------------------------------------|
| Ação             | Acessar tela de detalhes da tarefa             |
| Resultado esperado | Botão "Marcar como Concluída" não está disponível |

---

**CT03 — Usuário sem acesso ao grupo (P3)**

| Pré-condição     | Usuário logado, mas não pertence ao grupo familiar da tarefa |
|------------------|--------------------------------------------------------------|
| Ação             | Tentar acessar a tarefa diretamente pela URL                 |
| Resultado esperado | Página de erro ou redirecionamento, botão não exibido       |

