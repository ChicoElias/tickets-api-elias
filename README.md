# Tickets API

Tickets API is a compact Spring Boot backend project for managing IT support tickets. It is designed as a clean REST example that demonstrates CRUD operations, layered architecture, DTO usage, and local execution with an in-memory database.

## Why This Repository Matters

This project is smaller than my flagship backend projects, but it is still useful in a portfolio because it shows:

- a focused REST API with a clear scope
- separation between controller, service, repository, model, and dto layers
- local developer experience with H2 and Gradle
- a repository structure that is easy to clone, run, and review

## Tech Stack

- Java 17
- Spring Boot 3.3
- Spring Web
- Spring Data JPA
- H2 Database
- Gradle
- Lombok

## Project Structure

```text
src/main/java/cl/duoc/elias/delgado/ticketsapi
|-- ticket/controller
|-- ticket/dto
|-- ticket/model
|-- ticket/repository
`-- ticket/service
```

## Current Features

- create tickets
- list all tickets
- get ticket details by id
- update existing tickets
- delete tickets
- default status assignment to `OPEN` when status is not provided
- H2 console enabled for local inspection

## API Endpoints

Base URL: `http://localhost:8081`

- `POST /api/tickets`
- `GET /api/tickets`
- `GET /api/tickets/{id}`
- `PUT /api/tickets/{id}`
- `DELETE /api/tickets/{id}`

## Local Run

Prerequisites:

- Java 17+

Commands:

```bash
./gradlew bootRun
```

Useful URLs:

- API base URL: `http://localhost:8081`
- H2 console: `http://localhost:8081/h2-console`

## Portfolio Notes

I keep this repository as a concise backend example that is easy to explain in interviews. It is intentionally smaller than projects such as CareFlow AI, but it still reflects good structure and a clear REST-first mindset.

## Possible Next Improvements

- request validation
- global exception handling
- pagination and filtering
- security and authentication
- automated tests

## License

This project is licensed under the MIT License.
