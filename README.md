# Employee Management System

A Java-based Employee Management System developed using Maven, JDBC, and PostgreSQL. This project follows a layered architecture to ensure clean code organization and maintainability. It enables users to perform CRUD (Create, Read, Update, Delete) operations on employee records through a menu-driven console application.

---

## Project Overview

The Employee Management System is a console-based application that simplifies employee record management. It demonstrates core Java concepts, JDBC database connectivity, Maven project management, Object-Oriented Programming (OOP), and layered architecture.

---

## Features

- Add a new employee
- Update employee details
- Delete employee records
- Retrieve employee details by Employee ID
- Retrieve all employee records
- PostgreSQL database integration
- Menu-driven console application
- Layered architecture
- Modular and reusable code

---

## Technologies Used

| Technology | Description |
|------------|-------------|
| Java | Core programming language |
| Maven | Build and dependency management |
| JDBC | Database connectivity |
| PostgreSQL | Relational Database |
| Eclipse IDE | Development Environment |
| Git & GitHub | Version Control |

---

## Project Architecture

```
                 User
                   │
                   ▼
          Employee Controller
                   │
                   ▼
             Employee DAO
                   │
                   ▼
         JDBC Connection Layer
                   │
                   ▼
             PostgreSQL Database
```

### Package Structure

```
employee-management-system
│
├── src
│   └── main
│       └── java
│            └── com.qsp.employee_management_system
│
│                 ├── connection
│                 │      └── EmployeeConnection.java
│                 │
│                 ├── controller
│                 │      └── EmployeeController.java
│                 │
│                 ├── dao
│                 │      └── EmployeeDAO.java
│                 │
│                 └── entity
│                        └── Employee.java
│
├── pom.xml
└── README.md
```

---

## Employee Details Stored

The application manages the following employee information:

- Employee ID
- Employee Name
- Email
- Phone Number
- Gender
- Department
- Address
- Salary

---

## Database

Database: **PostgreSQL**

### Sample Table

```sql
CREATE TABLE employee (
    emp_id SERIAL PRIMARY KEY,
    emp_name VARCHAR(50),
    email VARCHAR(100),
    phone BIGINT,
    gender VARCHAR(10),
    department VARCHAR(50),
    address VARCHAR(100),
    salary DOUBLE PRECISION
);
```

---

## Prerequisites

Before running the project, ensure you have installed:

- Java JDK 8 or above
- Eclipse IDE
- Maven
- PostgreSQL
- PostgreSQL JDBC Driver

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/thulasi1507-skdt/Employee-Management-System.git
```

### 2. Open the Project

Import the project into Eclipse as an existing Maven project.

### 3. Configure PostgreSQL

Update your database credentials in the connection class.

Example:

```java
String url = "jdbc:postgresql://localhost:5432/employee_db";
String username = "postgres";
String password = "your_password";
```

### 4. Create the Employee Table

Run the SQL script provided above.

### 5. Run the Application

Execute:

```
EmployeeController.java
```

---

## Available Operations

✔ Add Employee

✔ Update Employee

✔ Delete Employee

✔ Retrieve Employee by ID

✔ Retrieve All Employees

---

## Object-Oriented Programming Concepts Used

- Classes & Objects
- Encapsulation
- Abstraction
- Layered Architecture
- Exception Handling
- JDBC API
- Maven Dependency Management

---

## Maven Dependency

```xml
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <version>42.7.11</version>
</dependency>
```

---

## Future Enhancements

- Implement a **Service Layer** between Controller and DAO for better business logic separation.
- Employee Login & Authentication
- Search Employee by Name
- Pagination for Employee Records
- Input Validation
- Logging using Log4j/SLF4J
- JUnit Test Cases
- Spring Boot REST API Version
- Spring Data JPA Integration
- Frontend using HTML, CSS, JavaScript or React

---

## Learning Outcomes

Through this project, I gained practical experience in:

- Java Programming
- Object-Oriented Programming
- JDBC
- PostgreSQL
- SQL CRUD Operations
- Maven Project Structure
- Layered Architecture
- GitHub Version Control

## Author

**Thulasi S**

**Aspiring Java Backend Developer**

📧 Email: thulasi15072005@gmail.com

🔗 LinkedIn:
https://linkedin.com/in/thulasi-s-96563b359

💻 GitHub:
https://github.com/thulasi1507-skdt

🌐 Portfolio:
https://thulasi1507-skdt.github.io/thulasi_portfolio/

---

## License

This project is developed for educational and learning purposes.
