# Documentação do Endpoint — Cadastro de Usuário

## Endpoint
`POST /usuarios`

## Descrição
Responsável pelo cadastro de novos familiares no sistema VôLembrar. Após o cadastro, o usuário poderá receber convites para grupos familiares vinculados a um idoso (RN07).

## Requisição

### Headers
| Key            | Value            |
|----------------|------------------|
| Content-Type   | application/json |

### Body
```json
{
  "nome": "string",
  "email": "string",
  "senha": "string"
}
```

### Regras de validação
- `nome`: obrigatório, não vazio
- `email`: obrigatório, formato válido (exemplo@dominio.com), único no sistema
- `senha`: obrigatória, mínimo 8 caracteres

---

## Respostas

### 201 — Cadastrado com sucesso
```json
{
  "status": "sucesso",
  "mensagem": "Usuário cadastrado com sucesso",
  "dados": {
    "idUsuario": "abc123",
    "nome": "Maria Silva",
    "email": "maria@email.com",
    "dataCriacao": "2026-06-01T10:00:00Z"
  }
}
```

### 400 — E-mail inválido
```json
{
  "status": "erro",
  "mensagem": "E-mail inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-06-01T10:00:00Z"
}
```

### 400 — Senha inválida
```json
{
  "status": "erro",
  "mensagem": "Senha inválida",
  "codigoErro": "SENHA_INVALIDA",
  "timestamp": "2026-06-01T10:00:00Z"
}
```

### 400 — Campo obrigatório ausente
```json
{
  "status": "erro",
  "mensagem": "Campo obrigatório não informado",
  "codigoErro": "CAMPO_OBRIGATORIO",
  "timestamp": "2026-06-01T10:00:00Z"
}
```

### 409 — E-mail já cadastrado
```json
{
  "status": "erro",
  "mensagem": "E-mail já cadastrado",
  "codigoErro": "EMAIL_DUPLICADO",
  "timestamp": "2026-06-01T10:00:00Z"
}