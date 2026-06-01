# Documentação do Endpoint — Cadastro de Idoso

## Endpoint
`POST /idosos`

## Descrição
Cadastra um novo idoso no sistema VôLembrar. Toda tarefa criada deve estar obrigatoriamente vinculada a um idoso previamente cadastrado (RN06). Apenas usuários autenticados podem realizar este cadastro.

## Requisição

### Headers
| Key           | Value              |
|---------------|--------------------|
| Content-Type  | application/json   |
| Authorization | Bearer {token_jwt} |

### Body
```json
{
  "nome": "string",
  "dataNascimento": "YYYY-MM-DD",
  "observacoes": "string (opcional)"
}
```

### Regras de validação
- `nome`: obrigatório, não vazio
- `dataNascimento`: obrigatório, formato YYYY-MM-DD, pessoa deve ter 60 anos ou mais
- `observacoes`: opcional

---

## Respostas

### 201 — Idoso cadastrado com sucesso
```json
{
  "status": "sucesso",
  "mensagem": "Idoso cadastrado com sucesso",
  "dados": {
    "idIdoso": "idoso01",
    "nome": "Dona Cleonice",
    "dataNascimento": "1945-03-12",
    "dataCriacao": "2026-06-01T10:00:00Z"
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

### 400 — Data de nascimento inválida
```json
{
  "status": "erro",
  "mensagem": "Data de nascimento inválida",
  "codigoErro": "DATA_INVALIDA",
  "timestamp": "2026-06-01T10:00:00Z"
}
```

### 400 — Idade não corresponde a idoso
```json
{
  "status": "erro",
  "mensagem": "Idade não corresponde a idoso",
  "codigoErro": "IDADE_INVALIDA",
  "timestamp": "2026-06-01T10:00:00Z"
}
```

### 401 — Não autorizado
```json
{
  "status": "erro",
  "mensagem": "Não autorizado",
  "codigoErro": "NAO_AUTORIZADO",
  "timestamp": "2026-06-01T10:00:00Z"
}
```