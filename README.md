# mod-devops
Modulo aula devops lowcode

# Introdução a APIs

## O que é uma API?
API (Application Programming Interface) é um conjunto de regras que permite que dois sistemas conversem entre si. Por exemplo, um app de clima usa uma API para buscar a previsão do tempo em outro servidor.

## APIs REST
O estilo mais comum de API na web. Usa o protocolo HTTP e normalmente troca dados em formato JSON.

### Métodos HTTP principais
| Método | Uso                  |
|--------|----------------------|
| GET    | Buscar dados         |
| POST   | Criar um recurso     |
| PUT    | Atualizar um recurso |
| DELETE | Remover um recurso   |

### Exemplo de requisição
```bash
curl https://api.exemplo.com/usuarios/1
```

### Exemplo de resposta
```json
{
  "id": 1,
  "nome": "Maria",
  "email": "maria@exemplo.com"
}
```

## Códigos de status comuns
- `200` OK
- `201` Criado
- `400` Requisição inválida
- `401` Não autorizado
- `404` Não encontrado
- `500` Erro interno do servidor

## Autenticação
Muitas APIs exigem uma chave (API key) ou um token enviado no cabeçalho da requisição:

```
Authorization: Bearer SEU_TOKEN
```