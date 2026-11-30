# API de Chamados de Suporte

**ALUNO:** Antonio Lucas da Costa Pereira

## Objetivo

Desenvolver uma API REST utilizando Python e Flask para gerenciamento de chamados de suporte técnico, como parte da atividade prática da disciplina.

A aplicação permite cadastrar chamados, listar todos os registros e consultar um chamado específico pelo seu identificador.

Os dados são armazenados em memória, utilizando estruturas Python, sem necessidade de banco de dados.

## Tecnologias utilizadas

- Python
- Flask
- uv

## Instalação das dependências

Com o repositório aberto no terminal, execute:

```bash
uv sync --locked
```

## Execução da aplicação

Para iniciar o servidor Flask, execute:

```bash
uv run flask --app app run --host=0.0.0.0 --port=5000
```

## Endpoints disponíveis

| Método | Rota | Descrição |
|---|---|---|
| GET | `/` | Verifica se a API está em funcionamento. |
| POST | `/chamados` | Cadastra um novo chamado. |
| GET | `/chamados` | Lista todos os chamados cadastrados. |
| GET | `/chamados/<id>` | Consulta um chamado pelo identificador. |

## Exemplo de cadastro

Para cadastrar um chamado, envie uma requisição POST para `/chamados`, utilizando JSON:

```json
{
  "titulo": "Impressora sem conexão",
  "descricao": "A impressora do laboratório não aparece na rede.",
  "solicitante": "Ana",
  "prioridade": "media"
}
```

### Exemplo de requisição pelo terminal

```bash
curl -i -X POST http://localhost:5000/chamados \
-H "Content-Type: application/json" \
-d '{"titulo":"Impressora sem conexão","descricao":"A impressora do laboratório não aparece na rede.","solicitante":"Ana","prioridade":"media"}'
```

### Resposta esperada

A API retorna HTTP 201 (Created), incluindo o identificador gerado automaticamente e o status inicial do chamado:

```json
{
  "id": 1,
  "titulo": "Impressora sem conexão",
  "descricao": "A impressora do laboratório não aparece na rede.",
  "solicitante": "Ana",
  "prioridade": "media",
  "status": "aberto"
}
```

## Listagem de chamados

Para consultar todos os chamados cadastrados:

```bash
curl -i http://localhost:5000/chamados
```

A API retorna HTTP 200 (OK) e um array JSON com os registros. Caso não existam chamados cadastrados, retorna um array vazio (`[]`).

## Consulta por identificador

Para consultar um chamado específico, informe seu ID na rota:

```bash
curl -i http://localhost:5000/chamados/1
```

Quando o chamado existe, a API retorna HTTP 200 (OK) e seus dados.

Caso o identificador não seja encontrado, retorna HTTP 404 (Not Found):

```json
{
  "mensagem": "Chamado não encontrado"
}
```

## Rota inicial

A aplicação também mantém a rota inicial da atividade anterior:

```bash
curl -i http://localhost:5000/
```

Resposta esperada:

```json
{
  "mensagem": "API de chamados em funcionamento"
}
```

## Armazenamento dos dados

Os chamados são armazenados em uma lista Python durante a execução da aplicação.

Os identificadores são gerados automaticamente e de forma sequencial. O status inicial de cada chamado é definido como `aberto`.

**Importante:** como os dados são mantidos somente em memória, eles são perdidos quando o servidor é reiniciado. Esse comportamento faz parte dos requisitos desta atividade.

## Acesso à aplicação

Com o servidor em execução, acesse:

```text
http://localhost:5000/
```

No GitHub Codespaces, também é possível acessar a aplicação pela porta `5000`, disponibilizada na aba **Ports**.