**Técnica:** Particionamento de Equivalência

## Contexto

Teste da tela onde o usuário edita os dados de uma tarefa existente no sistema VôLembrar. Abrange validações de campos obrigatórios, controle de permissões (RN08) e feedback visual ao usuário após as ações realizadas.

## Partições de Equivalência

| Classe | Partição Válida | Partição Inválida |
|---|---|---|
| Campo `Título` | Preenchido com 1 a 100 caracteres | Vazio |
| Campo `Data/Hora` | Data futura em formato válido | Data no passado ou formato inválido |
| Permissão (RN08) | Criador da tarefa ou admin do grupo | Membro comum sem permissão |
| Acesso à tela | Usuário autenticado com sessão ativa | Usuário sem autenticação (sem sessão) |

## Casos de Teste Derivados

| CT | Cenário | Ação Realizada | Resultado Esperado |
|---|---|---|---|
| CT01 | Edição com dados válidos pelo criador | Preencher título válido e clicar em salvar | Mensagem "Tarefa atualizada com sucesso" exibida na tela |
| CT02 | Tentar salvar sem preencher o título | Limpar campo título e clicar em salvar | Mensagem de erro "Título obrigatório" exibida na tela |
| CT03 | Membro sem permissão acessa lista de tarefas | Logar como membro comum e navegar para `/tarefas` | Botão de editar (`button.editar-tarefa`) não visível (RN08) |
| CT04 | Usuário não autenticado acessa URL de edição | Acessar `/tarefas/{id}/editar` sem login ativo | Redirecionado para tela de login (`/login`) |
| CT05 | Admin do grupo edita tarefa de outro membro | Admin acessa edição, altera título e salva | Mensagem "Tarefa atualizada com sucesso" exibida na tela |

## Critério de Aprovação

- **CT01 e CT05:** Mensagem de confirmação visível após salvar
- **CT02:** Mensagem de erro "Título obrigatório" exibida; tarefa não é salva
- **CT03:** Elemento `button.editar-tarefa` não encontrado no DOM para o membro
- **CT04:** URL atual contém `/login` após tentativa de acesso sem autenticação

## Regras de Negócio Cobertas

| Regra | CT(s) |
|---|---|
| **RN08** — Apenas criador ou admin pode editar tarefas | CT03, CT05 |
