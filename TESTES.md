# Testes da API de Chamados

## 1. Cadastro de chamado (POST /chamados)
- Resultado: **201 Created**.
- Chamado cadastrado com ID gerado automaticamente.
- Status inicial definido como `aberto`.
- Dados retornados corretamente em JSON.

## 2. Listagem de chamados (GET /chamados)
- Resultado: **200 OK**.
- A API retornou os chamados cadastrados em formato de array.
- Após a exclusão de todos os registros, retornou `[]`.

## 3. Consulta por ID (GET /chamados/{chamado_id})
- Resultado: **200 OK** para o chamado existente.
- Resultado: **404 Not Found** para o ID inexistente (999).
- Mensagem retornada: `Chamado não encontrado`.

## 4. Atualização de chamado (PUT /chamados/{chamado_id})
- Resultado: **200 OK** para a atualização do chamado existente.
- Dados atualizados corretamente, mantendo o mesmo ID.
- Após reiniciar a API, os dados atualizados permaneceram salvos no banco SQLite.
- Resultado: **404 Not Found** para o ID inexistente (999).

## 5. Exclusão de chamado (DELETE /chamados/{chamado_id})
- Resultado: **204 No Content** para a exclusão do chamado existente.
- Nenhum corpo retornado na resposta.
- Após reiniciar a API, o registro continuou excluído.
- Resultado: **404 Not Found** para o ID inexistente (999).

## 6. Persistência dos dados
- Os dados cadastrados permaneceram disponíveis após reiniciar a API.
- As alterações realizadas pelo PUT foram preservadas após reiniciar a aplicação.
- A exclusão realizada pelo DELETE foi preservada após reiniciar a aplicação.

## Conclusão
Os testes realizados confirmaram o funcionamento das operações de cadastro, consulta, listagem, atualização e exclusão de chamados, incluindo o tratamento de IDs inexistentes e a persistência dos dados no banco SQLite.