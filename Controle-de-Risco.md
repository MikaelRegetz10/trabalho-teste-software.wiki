## Objetivo

Definir testes para prevenir ou detectar os modos de falha identificados na análise FMEA.

| Controle | Modo de Falha | Descrição do Teste |
|-----------|---------------|-------------------|
| CT01 | F01-F02 | Verificar obrigatoriedade dos campos do cadastro do idoso |
| CT02 | F03 | Tentar cadastrar idosos duplicados |
| CT03 | F04 | Testar confirmação antes da exclusão |
| CT04 | F05 | Validar persistência dos dados cadastrados |
| CT05 | F06-F09 | Executar fluxo completo de convite e aceite |
| CT06 | F07 | Tentar reenviar convite já existente |
| CT07 | F08 | Informar e-mails inválidos |
| CT08 | F10 | Testar remoção de familiar |
| CT09 | F11 | Criar tarefa sem idoso associado |
| CT10 | F12-F15 | Validar datas e horários das tarefas |
| CT11 | F16 | Criar tarefa sem responsável |
| CT12 | F17-F18 | Validar atribuição de responsáveis |
| CT13 | F19-F20 | Testar permissões de edição e exclusão |
| CT14 | F21 | Verificar envio de notificações |
| CT15 | F22-F25 | Testar horário, destinatário e frequência das notificações |
| CT16 | F26-F27 | Testar atualização simultânea entre usuários |
| CT17 | F28 | Concluir tarefa e verificar registro |
| CT18 | F29 | Comparar histórico exibido com banco de dados |
| CT19 | F30 | Validar associação correta do histórico ao idoso |
| CT20 | Todos | Executar testes de regressão antes das entregas |