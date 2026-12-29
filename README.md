# microservicesProject

Multi-module Spring Boot banking backend split into three domain processing services with PostgreSQL, Flyway migrations, and Docker Testcontainers.

## Modules

- `client-processing` — client profiles, users, banking products, and client-product bindings (`Client`, `User`, `Product`, `ClientProduct`).
- `account-processing` — bank accounts, cards, payments, and transactions (`Account`, `Card`, `Payment`, `Transaction`).
- `credit-processing` — credit product and payment registries (`ProductRegistry`, `PaymentRegistry`).

## Tech Stack

- Java, Spring Boot 3.5, Spring Data JPA
- PostgreSQL, Flyway
- Docker / Testcontainers
- Lombok, Maven

## Running Locally

### Prerequisites
- Java 17+
- Maven
- Running Docker daemon (PostgreSQL containers are started automatically via Testcontainers)

### Build

```bash
mvn clean install
```

### Run a Service

Each module has its own Spring Boot entry point (`AppClient`, `AppAccount`, `AppCredit`). On startup, `LocalDataSource` spins up a PostgreSQL Testcontainer in Docker and Flyway applies `V1__init.sql` and `V2__insert_test_data.sql` automatically.

```bash
mvn -pl client-processing spring-boot:run
```
