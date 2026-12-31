# Quarkus Database Connection Demo

A learning project demonstrating how a Quarkus REST API connects to a relational database and exposes CRUD-style endpoints for employee records.

## What it demonstrates

- Quarkus REST endpoints backed by a database
- Creating records with a `POST` request
- Fetching a single record by ID
- Fetching all records
- Verifying persisted data directly in the database

## Tech stack

- Java
- Quarkus
- Relational database (see `database-connection-demo/src/main/resources/application.properties` for the configured datasource)
- Maven

## Project layout

The application lives in the [`database-connection-demo`](database-connection-demo) folder:

```text
database-connection-demo/
├── src/
│   ├── main/
│   │   ├── java/          # REST resources and entities
│   │   └── resources/     # application.properties (datasource config)
│   └── test/
└── pom.xml
```

## Running locally

```bash
cd database-connection-demo
./mvnw quarkus:dev
```

The API then runs at http://localhost:8080, with the Quarkus Dev UI at http://localhost:8080/q/dev/ in dev mode. Make sure the database configured in `application.properties` is running before starting the application.

## Screenshots

### POST request — create a record

[POST Request](https://github.com/Rushi-Jadhav-30/Quarkus_Database_connection/assets/168202202/8f0f841f-dbf2-44e0-a455-224e3bf8d7d0)

### GET by ID

![get_by_id](https://github.com/Rushi-Jadhav-30/Quarkus_Database_connection/assets/168202202/482d5dab-132c-4c8d-a193-a43f566072f2)

### GET all records

![Get all the elements](https://github.com/Rushi-Jadhav-30/Quarkus_Database_connection/assets/168202202/48e51169-a343-4827-bc17-04b566072f2)

### Data in the database

![Database](https://github.com/Rushi-Jadhav-30/Quarkus_Database_connection/assets/168202202/9c2c4204-9551-4ab5-9b85-50575c4a355d)

## Author

**Rushikesh Jadhav** — Java Backend Developer (Spring Boot, Kafka, AWS), Pune, India.
GitHub: [@Rushi-Jadhav-30](https://github.com/Rushi-Jadhav-30)
