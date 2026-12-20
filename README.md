# Expense

A REST API for splitting shared expenses inside groups, built with Spring Boot 3, Java 21 and PostgreSQL.

## What it does

- **Users:** create, update, look up and delete users.
- **Groups:** modeled in the domain; an expense can belong to a group.
- **Expenses:** record an expense with who paid how much and what each participant owes. Each participant's share is stored as a `UserExpense` row, so balances can be computed per user and per group.
- **Split types:** `EQUAL`, `UNEQUAL`, `PERCENTAGE` and `SHARES` are modeled in the domain.

## Design

- Layered Spring structure: controllers → services → Spring Data JPA repositories.
- Money is held as `BigDecimal`, never floating point.
- An expense and its per-user shares are separate entities, which keeps "who paid" and "who owes" independent.

## Running locally

1. Start PostgreSQL and create a database named `expensedb`.
2. Set the connection details as environment variables:

   ```bash
   export DB_USERNAME=your_db_user
   export DB_PASSWORD=your_db_password
   # optional, defaults to jdbc:postgresql://localhost:5432/expensedb
   export DB_URL=jdbc:postgresql://localhost:5432/expensedb
   ```

3. Run the app:

   ```bash
   ./mvnw spring-boot:run
   ```

The API is served under `/api` (for example `/api/users`, `/api/expenses`).

## Roadmap

- Group and transaction endpoints.
- Settle-up: compute the minimal set of payments that clears a group's balances.
- Apply the split types when an expense is created, instead of requiring explicit shares.
- Integration tests with Testcontainers.
