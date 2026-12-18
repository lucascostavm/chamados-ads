# API de Chamados de Suporte

**ALUNO:** Antonio Lucas da Costa Pereira

## Objetivo

Desenvolver uma API REST utilizando Python e Flask, como parte das atividades práticas do curso.

A aplicação permite o gerenciamento de chamados de suporte, possibilitando cadastrar, listar, consultar, atualizar e excluir chamados, com armazenamento persistente em banco de dados SQLite.

## Tecnologias utilizadas

- Python
- Flask
- SQLite
- Flasgger
- uv

## Requisitos

- Python 3.14 ou superior.
- uv instalado.

## Instalação das dependências

Com o repositório aberto no terminal, execute:

```bash
uv sync --locked
```

## Inicialização do banco de dados

Para criar as tabelas necessárias no banco SQLite, execute:

```bash
uv run flask --app app init-db
```

O banco de dados será armazenado na pasta `instance/`. A inicialização não apaga os registros existentes.

## Execução da aplicação

Para iniciar o servidor Flask, execute:

```bash
uv run flask --app app run --host=0.0.0.0 --port=5000
```

## Documentação Swagger

Com a aplicação em execução, acesse a documentação interativa da API pelo endereço:

```text
http://localhost:5000/apidocs/
```

## Rotas disponíveis

| Método | Rota | Descrição |
|---|---|---|
| GET | `/` | Verifica se a API está em funcionamento. |
| POST | `/chamados` | Cadastra um novo chamado. |
| GET | `/chamados` | Lista todos os chamados cadastrados. |
| GET | `/chamados/<id>` | Consulta um chamado específico pelo ID. |
| PUT | `/chamados/<id>` | Atualiza os dados de um chamado. |
| DELETE | `/chamados/<id>` | Exclui um chamado. |

## Exemplos de utilização

### 1. Cadastrar um chamado

**Requisição:**

```http
POST /chamados
```

**Corpo da requisição (JSON):**

```json
{
  "titulo": "Computador sem funcionamento",
  "descricao": "Computador da secretaria não está funcionando.",
  "solicitante": "Ana",
  "prioridade": "media"
}
```

O chamado cadastrado recebe um identificador gerado pelo banco de dados e inicia com o status `aberto`.

### 2. Listar chamados

**Requisição:**

```http
GET /chamados
```

Retorna a lista de chamados cadastrados no banco de dados.

### 3. Consultar chamado específico

**Requisição:**

```http
GET /chamados/1
```

Retorna os dados do chamado correspondente ao identificador informado.

### 4. Atualizar um chamado

**Requisição:**

```http
PUT /chamados/1
```

**Corpo da requisição (JSON):**

```json
{
  "titulo": "Computador em manutenção",
  "descricao": "Computador encaminhado para manutenção.",
  "solicitante": "Ana",
  "prioridade": "alta",
  "status": "em andamento"
}
```

Atualiza os dados do chamado informado, preservando seu identificador.

### 5. Excluir um chamado

**Requisição:**

```http
DELETE /chamados/1
```

Exclui o chamado correspondente ao identificador informado.

## Armazenamento dos dados

Os chamados são armazenados em um banco de dados SQLite, permitindo que os registros permaneçam salvos mesmo após o encerramento ou reinicialização da aplicação.

O arquivo do banco de dados é armazenado localmente na pasta `instance/`.

## Acesso à aplicação

Com o servidor em execução, acesse:

```text
http://localhost:5000/
```

No GitHub Codespaces, também é possível acessar a aplicação pela porta `5000`, disponibilizada na aba **Ports**.

## Desenvolvimento

Projeto desenvolvido como atividade prática do curso, com implementação de operações CRUD e persistência de dados utilizando Python, Flask e SQLite.