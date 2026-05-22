# Produtos API - Spring Boot

API REST CRUD de produtos desenvolvida com Java e Spring Boot.

---

# Tecnologias utilizadas

- Java 17
- Spring Boot
- Maven
- Spring Data JPA
- H2 Database
- Postman

---

# Funcionalidades

- Criar produto
- Listar produtos
- Buscar produto por ID
- Atualizar produto
- Deletar produto

---

# Estrutura do projeto

```text
src/
 ├── controller
 ├── service
 ├── repository
 ├── model
```

---

# Endpoints

## Listar produtos

GET
```http
http://localhost:8081/produtos
```

---

## Buscar produto por ID

GET
```http
http://localhost:8081/produtos/1
```

---

## Criar produto

POST
```http
http://localhost:8081/produtos
```

Body:

```json
{
  "nome": "Notebook",
  "preco": 3500,
  "quantidade": 5
}
```

---

## Atualizar produto

PUT
```http
http://localhost:8081/produtos/1
```

---

## Deletar produto

DELETE
```http
http://localhost:8081/produtos/1
```

---

# Como executar o projeto

## Clonar repositório

```bash
git clone URL_DO_REPOSITORIO
```

---

## Entrar na pasta

```bash
cd produtos-api
```

---

## Executar aplicação

```bash
.\mvnw spring-boot:run
```

---

# Console H2

```text
http://localhost:8081/h2-console
```

JDBC URL:

```text
jdbc:h2:mem:testdb
```

---

# Collection Postman

A collection está disponível na pasta:

```text
postman/
```

---

# Prints da aplicação

Os prints da API funcionando estão na pasta:

```text
prints/
```

---

# Autor

Daniel de Abreu Oliveira