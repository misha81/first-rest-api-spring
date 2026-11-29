# First REST API (Spring Boot)

A REST API for managing products (exercise 16, Task 2), built with Spring Web,
Spring Data JPA and an in-memory H2 database, documented with Swagger UI.

## How to run

Run `FirstRestApiSpringApplication`. The application starts on `http://localhost:8080`.

| Tool | URL |
|---|---|
| API | `http://localhost:8080/api/v1/products` |
| Swagger UI | `http://localhost:8080/swagger-ui/index.html` |
| H2 console | `http://localhost:8080/console` (JDBC URL `jdbc:h2:mem:testdb`, user `sa`, empty password) |

## Endpoints

| Method | URL | Description | Success |
|---|---|---|---|
| POST | `/api/v1/products` | Create product | 201 |
| GET | `/api/v1/products/{id}` | Get product by id | 200 |
| GET | `/api/v1/products` | Get all products | 200 |
| PUT | `/api/v1/products/{id}` | Update product | 200 |
| DELETE | `/api/v1/products/{id}` | Delete product | 204 |

A missing product returns `404` with `{"message": "Product with {id} not found"}`.

![Swagger UI](screenshots/01-swagger-ui.png)

## Use cases

### 1. Create a product
POST with `{ "name": "one" }` returns `201 Created` and the generated id.

![Create](screenshots/02-post-create.png)

### 2. Get a product by id
![Get by id](screenshots/03-get-by-id.png)

### 3. Get a product that does not exist
![Get not found](screenshots/04-get-not-found.png)

### 4. Update a product
PUT with `{ "name": "twoAfterUpdate" }` returns `200 OK`.

![Update](screenshots/05-put-update.png)

Updating a non-existing product:

![Update not found](screenshots/06-put-not-found.png)

### 5. Get all products
![Get all](screenshots/07-get-all.png)

### 6. Delete a product
DELETE returns `204 No Content`.

![Delete](screenshots/08-delete.png)

Deleting a non-existing product:

![Delete not found](screenshots/09-delete-not-found.png)

### 7. Data stored in the database
Result of `SELECT * FROM PRODUCTS` in the H2 console after the actions above.

![H2](screenshots/10-h2-select.png)
