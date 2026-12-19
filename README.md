# Student Registration System

A web-based Student Registration System developed for Lab Sheet 04 of COSC 32133 / BECS 32263 – Full-Stack Software Development.

## Technologies

- Java 17
- Spring Boot
- Spring Data JPA
- Thymeleaf
- H2 Database
- HTML and CSS
- Maven

## Features

- Register new students
- View registered students
- Edit and update student details
- Delete student records
- Form validation
- Persistent H2 database

## How to Run

1. Clone this repository.
2. Open the project in VS Code.
3. Run `.\mvnw.cmd spring-boot:run` on Windows.
4. Open http://localhost:8081/students.

## H2 Database Console

- URL: http://localhost:8081/h2-console
- JDBC URL: jdbc:h2:file:./data/studentdb
- Username: sa
- Password: Leave blank.