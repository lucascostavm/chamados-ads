# Testes manuais da API de chamados

**Projeto:** API de chamados  
**Disciplina:** ADS0021  
**Documentação utilizada:** Swagger / Flasgger (`/apidocs/`)  
**Resultado geral:** 10 testes executados com sucesso.

## Resumo dos resultados

| Nº | Operação | Método e rota | Resultado esperado | Resultado obtido |
|---:|---|---|---|---|
| 1 | Cadastrar chamado | `POST /chamados` | 201 Created | 201 — aprovado |
| 2 | Consultar chamado existente | `GET /chamados/1` | 200 OK | 200 — aprovado |
| 3 | Atualizar chamado | `PUT /chamados/1` | 200 OK | 200 — aprovado |
| 4 | Excluir chamado existente | `DELETE /chamados/1` | 204 No Content | 204 — aprovado |
| 5 | Consultar chamado excluído | `GET /chamados/1` | 404 Not Found | 404 — aprovado |
| 6 | Listar chamados após exclusão | `GET /chamados` | 200 OK e lista vazia | 200 e `[]` — aprovado |
| 7 | Consultar ID inexistente | `GET /chamados/999` | 404 Not Found | 404 — aprovado |
| 8 | Excluir ID inexistente | `DELETE /chamados/999` | 404 Not Found | 404 — aprovado |
| 9 | Cadastrar segundo chamado | `POST /chamados` | 201 Created | 201 — aprovado |
| 10 | Listar segundo chamado | `GET /chamados` | 200 OK e lista com o chamado cadastrado | 200 — aprovado |

## Detalhamento dos testes

### Teste 1 — Cadastrar chamado
- **Requisição:** `POST /chamados`
- **Dados enviados:** título “Impressora sem conexão”; descrição “A impressora não aparece na rede.”; solicitante “Ana”; prioridade `media`.
- **Resultado:** HTTP 201 Created.
- **Verificação:** chamado criado com ID `1` e status `aberto`.

### Teste 2 — Consultar chamado por ID
- **Requisição:** `GET /chamados/1`
- **Resultado:** HTTP 200 OK.
- **Verificação:** a API retornou os dados do chamado de Ana.

### Teste 3 — Atualizar chamado
- **Requisição:** `PUT /chamados/1`
- **Alterações:** descrição “Problema persiste após reinicialização.”, prioridade `alta` e status `em andamento`.
- **Resultado:** HTTP 200 OK.
- **Verificação:** os dados foram atualizados e o ID permaneceu `1`.

### Teste 4 — Excluir chamado existente
- **Requisição:** `DELETE /chamados/1`
- **Resultado:** HTTP 204 No Content.
- **Verificação:** a API confirmou a exclusão sem retornar corpo na resposta.

### Teste 5 — Consultar chamado após exclusão
- **Requisição:** `GET /chamados/1`
- **Resultado:** HTTP 404 Not Found.
- **Verificação:** resposta `{"mensagem": "Chamado não encontrado"}`.

### Teste 6 — Listar chamados após exclusão
- **Requisição:** `GET /chamados`
- **Resultado:** HTTP 200 OK.
- **Verificação:** a API retornou uma lista vazia (`[]`).

### Teste 7 — Consultar ID inexistente
- **Requisição:** `GET /chamados/999`
- **Resultado:** HTTP 404 Not Found.
- **Verificação:** resposta `{"mensagem": "Chamado não encontrado"}`.

### Teste 8 — Excluir ID inexistente
- **Requisição:** `DELETE /chamados/999`
- **Resultado:** HTTP 404 Not Found.
- **Verificação:** a API retornou a mensagem de chamado não encontrado.

### Teste 9 — Cadastrar segundo chamado
- **Requisição:** `POST /chamados`
- **Dados enviados:** título “Computador não liga”; descrição “Computador da secretaria não está ligando.”; solicitante “Carlos”; prioridade `alta`.
- **Resultado:** HTTP 201 Created.
- **Verificação:** chamado criado com ID `2` e status `aberto`.

### Teste 10 — Listar chamados
- **Requisição:** `GET /chamados`
- **Resultado:** HTTP 200 OK.
- **Verificação:** a lista retornou o chamado de Carlos, com ID `2`, prioridade `alta` e status `aberto`.

## Conclusão

Os dez testes manuais foram executados pela interface Swagger e apresentaram os códigos HTTP esperados. As operações de cadastro, consulta, atualização, exclusão e listagem, assim como os tratamentos de chamados inexistentes, foram verificadas com sucesso.
