# API de Chamados de Suporte

**ALUNO:** Antonio Lucas da Costa Pereira

## Objetivo

Desenvolver uma API REST utilizando Python e Flask, como parte das atividades práticas do curso.

A aplicação permite o gerenciamento de chamados de suporte, possibilitando cadastrar novos chamados, consultar todos os registros e buscar um chamado específico pelo seu identificador.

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

## Rotas disponíveis

| Método | Rota | Descrição |
|---|---|---|
| GET | `/` | Verifica se a API está em funcionamento. |
| POST | `/chamados` | Cadastra um novo chamado. |
| GET | `/chamados` | Lista todos os chamados cadastrados. |
| GET | `/chamados/<id>` | Consulta um chamado específico pelo ID. |

## Exemplos de utilização

### 1. Verificar funcionamento da API

**Requisição:**

```http
GET /
```

### 2. Cadastrar um chamado

**Requisição:**

```http
POST /chamados
```

**Corpo da requisição (JSON):**

```json
{
  "descricao": "Computador da secretaria não está funcionando"
}
```

O chamado cadastrado recebe um identificador e inicia com o status `aberto`.

### 3. Listar chamados

**Requisição:**

```http
GET /chamados
```

Retorna a lista de chamados cadastrados na aplicação.

### 4. Consultar chamado específico

**Requisição:**

```http
GET /chamados/1
```

Retorna os dados do chamado correspondente ao identificador informado.

## Armazenamento dos dados

Nesta etapa, os chamados são armazenados em memória durante a execução da aplicação. Portanto, os registros são reiniciados quando o servidor é encerrado.

## Acesso à aplicação

Com o servidor em execução, acesse:

```text
http://localhost:5000/
```

No GitHub Codespaces, também é possível acessar a aplicação pela porta `5000`, disponibilizada na aba **Ports**.

## Desenvolvimento

Projeto desenvolvido como atividade prática do curso, com implementação gradual dos conceitos de desenvolvimento de APIs REST utilizando Python e Flask.