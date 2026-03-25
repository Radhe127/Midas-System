# Midas Core

Midas Core is a Spring Boot service that consumes transactions from Kafka, validates and persists them in H2, enriches valid transactions with an incentive value from an external API, updates user balances, and exposes a REST endpoint for querying balances.

## Features

- Kafka consumer for `Transaction` messages on topic `trader-updates`
- Transaction validation rules:
	- Sender exists
	- Recipient exists
	- Sender balance is greater than or equal to transaction amount
- Persistence with JPA/H2:
	- `UserRecord` entity for users and balances
	- `TransactionRecord` entity for processed transactions
	- `TransactionRecord` stores `amount` and `incentive`
	- `TransactionRecord` has many-to-one relationships to sender/recipient users
- Incentive API integration:
	- POSTs valid transaction JSON to `http://localhost:8080/incentive`
	- Applies returned incentive to recipient balance
- Balance query API:
	- `GET /balance?userId=<id>` on port `33400`
	- Returns `Balance {amount=0.0}` when user does not exist

## Tech Stack

- Java 17
- Spring Boot 3.2.5
- Spring Data JPA
- Spring Kafka
- H2 in-memory database
- Maven

## Project Structure

- `src/main/java/com/jpmc/midascore/component`
	- `TransactionListener`: Kafka listener for transactions
	- `DatabaseConduit`: validation, incentive call, persistence, balance updates
	- `BalanceController`: REST endpoint for balance queries
- `src/main/java/com/jpmc/midascore/entity`
	- `UserRecord`
	- `TransactionRecord`
- `src/main/java/com/jpmc/midascore/foundation`
	- `Transaction`, `Incentive`, `Balance`
- `src/main/java/com/jpmc/midascore/repository`
	- `UserRepository`, `TransactionRepository`
- `services/transaction-incentive-api.jar`
	- External incentive API used during processing

## Configuration

Main configuration lives in `application.yml`:

- Server port: `33400`
- Kafka topic: `trader-updates`
- H2 datasource: `jdbc:h2:mem:midas`
- Kafka JSON serializer/deserializer for `Transaction`

## Runtime Flow

1. A `Transaction` arrives via Kafka.
2. Service validates sender, recipient, and sender funds.
3. If valid, service calls incentive API (`/incentive`).
4. Service persists a `TransactionRecord` with amount and incentive.
5. Service updates balances:
	 - Sender: `-amount`
	 - Recipient: `+amount + incentive`
6. If invalid, transaction is discarded and nothing is persisted.

## Running Locally

### 1) Start incentive API

```bash
java -jar services/transaction-incentive-api.jar
```

### 2) Start Midas Core

```bash
mvn spring-boot:run
```

## Running Tests

Run all tests:

```bash
mvn test
```

Run an individual task test:

```bash
mvn -Dtest=TaskFiveTests test
```

Note: Task tests rely on embedded Kafka and fixture data under `src/test/resources/test_data`.

## Balance API Example

Request:

```bash
curl "http://localhost:33400/balance?userId=9"
```

Response body (JSON):

```json
{"amount":3434.0002}
```
