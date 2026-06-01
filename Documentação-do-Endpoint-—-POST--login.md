# Documentação do Endpoint — Login de Usuário

## Endpoint
`POST /login`

## Descrição
Autentica um usuário previamente cadastrado no VôLembrar e retorna um token JWT para acesso às rotas protegidas do sistema (RNF2).

## Requisição

### Headers
| Key          | Value            |
|--------------|------------------|
| Content-Type | application/json |

### Body
```json
{
  "email": "string",
  "senha": "string"
}
```

---

## Respostas

### 200 — Login realizado com sucesso
```json
{
  "status": "sucesso",
  "mensagem": "Login realizado com sucesso",
  "dados": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "idUsuario": "abc123",
    "nome": "Maria Silva"
  }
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

### 401 — Usuário não encontrado
```json
{
  "status": "erro",
  "mensagem": "Usuário não encontrado",
  "codigoErro": "USUARIO_NAO_ENCONTRADO",
  "timestamp": "2026-06-01T10:00:00Z"
}
```

### 401 — Senha incorreta
```json
{
  "status": "erro",
  "mensagem": "Senha incorreta",
  "codigoErro": "SENHA_INCORRETA",
  "timestamp": "2026-06-01T10:00:00Z"
}