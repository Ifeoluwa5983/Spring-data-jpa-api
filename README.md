# Spring Data JPA Employee API

A Spring Boot REST API that performs CRUD operations on an employee directory stored in MySQL, using Spring Data JPA.

## Features

- `Employee` entity with id, first name, last name and email, mapped to the `Employee` table.
- `EmployeeRepository` extends `JpaRepository`, so no SQL or DAO code is written by hand.
- A service layer (`EmployeeService`, `EmployeeServiceImpl`) between the controller and the repository.
- Returns an error when an employee id is not found.

## API endpoints

All routes are under `/api`:

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/employees` | List all employees |
| GET | `/api/employees/{employeeId}` | Get one employee |
| POST | `/api/employees` | Create an employee (JSON body) |
| PUT | `/api/employees` | Update an employee (JSON body with `id`) |
| DELETE | `/api/employees/{employeeId}` | Delete an employee |

Example body:

```json
{ "firstName": "Ada", "lastName": "Lovelace", "email": "ada@example.com" }
```

## Tech stack

- Java 11
- Spring Boot 2.3.4 (Web, Data JPA, DevTools)
- MySQL with `mysql-connector-java`
- Maven (wrapper included)

## Project structure

```
src/main/java/com/techielady/demo/cruddemo/
  CruddemoApplication.java    Spring Boot entry point
  controller/                 EmployeeRestController
  services/                   EmployeeService and EmployeeServiceImpl
  dao/                        EmployeeRepository
  entity/                     Employee
src/main/resources/application.properties
```

## Getting started

Prerequisites: JDK 11 and a MySQL server.

1. Create a database named `employee_directory` with an `Employee` table (`id`, `first_name`, `last_name`, `email`).
2. Set `spring.datasource.url`, `spring.datasource.username` and `spring.datasource.password` in `src/main/resources/application.properties`.
3. Start the app:

```bash
./mvnw spring-boot:run
```

The API runs on `http://localhost:8080`.
