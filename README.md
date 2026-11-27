# API Carros — Concessionária

API REST desenvolvida com **Spring Boot** para gerenciar o cadastro de veículos de uma concessionária, com operações de CRUD persistidas em banco de dados **MySQL** via **Spring Data JPA**.

## Tecnologias

- Java 17+
- Spring Boot 3.3 (Spring Web, Spring Data JPA, Bean Validation)
- MySQL 8
- Maven

## Estrutura do projeto

```
src/main/java/br/com/concessionaria/carros
├── ApiCarrosApplication.java        # Classe principal
├── controller/CarroController.java  # Endpoints REST
├── dto/CarroRequest.java            # Dados de entrada (com validação)
├── exception/                       # Exceção 404 + tratamento global de erros
├── model/Carro.java                 # Entidade JPA
├── repository/CarroRepository.java  # Repositório (JpaRepository)
└── service/CarroService.java        # Regras de negócio
```

## Entidade `Carro`

| Campo           | Tipo    | Descrição                               |
|-----------------|---------|-----------------------------------------|
| `id`            | Long    | Identificador único, gerado pelo banco  |
| `marca`         | String  | Fabricante do veículo                   |
| `modelo`        | String  | Modelo do veículo                       |
| `anoFabricacao` | Integer | Ano em que o veículo foi fabricado      |
| `anoModelo`     | Integer | Ano correspondente ao modelo            |
| `motorizacao`   | String  | Especificação do motor                  |

## Endpoints

| Método | Endpoint       | Descrição                  | Sucesso          | Erros     |
|--------|----------------|----------------------------|------------------|-----------|
| POST   | `/carros`      | Cadastrar novo veículo     | 201 Created      | 400       |
| GET    | `/carros`      | Listar todos os veículos   | 200 OK           | —         |
| GET    | `/carros/{id}` | Consultar veículo pelo ID  | 200 OK           | 404       |
| PUT    | `/carros/{id}` | Atualizar veículo          | 200 OK           | 400, 404  |
| DELETE | `/carros/{id}` | Excluir veículo            | 204 No Content   | 404       |

## Como executar

### 1. Banco de dados

Tenha um MySQL rodando em `localhost:3306` com usuário `root` e senha `root`.
O banco `concessionaria` e a tabela `carros` são criados automaticamente.

Se tiver Docker, basta:

```bash
docker compose up -d
```

Para usar outro usuário/senha/URL, edite `src/main/resources/application.properties` ou defina as variáveis de ambiente `DB_URL`, `DB_USERNAME` e `DB_PASSWORD`.

### 2. Aplicação

```bash
mvn spring-boot:run
```

A API ficará disponível em `http://localhost:8080`.

### 3. Testes automatizados (opcional)

```bash
mvn test
```

Os testes usam um banco H2 em memória, então não precisam do MySQL.

## Exemplos de requisição

**Cadastrar** — `POST /carros`

```json
{
  "marca": "Volkswagen",
  "modelo": "Golf",
  "anoFabricacao": 2020,
  "anoModelo": 2021,
  "motorizacao": "1.4 TSI"
}
```

Resposta `201 Created`:

```json
{
  "id": 1,
  "marca": "Volkswagen",
  "modelo": "Golf",
  "anoFabricacao": 2020,
  "anoModelo": 2021,
  "motorizacao": "1.4 TSI"
}
```

**Erro de validação** — `400 Bad Request`:

```json
{
  "timestamp": "2026-11-23T10:15:30",
  "status": 400,
  "erro": "Bad Request",
  "mensagem": "Dados inválidos",
  "campos": { "modelo": "O modelo é obrigatório" }
}
```

### Com cURL

```bash
curl -X POST http://localhost:8080/carros -H "Content-Type: application/json" \
  -d '{"marca":"Volkswagen","modelo":"Golf","anoFabricacao":2020,"anoModelo":2021,"motorizacao":"1.4 TSI"}'

curl http://localhost:8080/carros
curl http://localhost:8080/carros/1

curl -X PUT http://localhost:8080/carros/1 -H "Content-Type: application/json" \
  -d '{"marca":"Volkswagen","modelo":"Golf GTI","anoFabricacao":2020,"anoModelo":2021,"motorizacao":"2.0 TSI"}'

curl -X DELETE http://localhost:8080/carros/1
```

### Com Postman

Importe o arquivo `postman/api-carros.postman_collection.json`. A requisição de cadastro salva o ID gerado automaticamente, e as demais o reutilizam.
