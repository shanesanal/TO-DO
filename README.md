# TODO Backend

A simple Spring Boot + MySQL backend for managing TODO items.

## Requirements
- Java 17+
- Maven 3.9+
- MySQL 8+
- Visual Studio Code (optional, for editing)

## Configure database
Update `src/main/resources/application.properties`:
- `spring.datasource.username`
- `spring.datasource.password`

Ensure MySQL is running locally and that your user has permission to create `todo_db`.

## Run locally
mvn spring-boot:run

The API will be available at http://localhost:8080.

## API endpoints
- GET /api/todos
- GET /api/todos/{id}
- POST /api/todos
- PUT /api/todos/{id}
- DELETE /api/todos/{id}

### Example request
POST /api/todos
Content-Type: application/json
{
  "title": "Buy milk",
  "description": "2% milk",
  "completed": false
}

