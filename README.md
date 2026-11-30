# Student Management System

A RESTful Student Management System built using **Java 17, Spring Boot, Spring Data JPA, Hibernate, MySQL, and Basic Spring Security**.

This project was developed as part of the course/lab experiments. It progressively introduces REST APIs, database persistence, repository queries, entity relationships, input validation, API testing, and authentication.

## 1. Project Overview

The Student Management System provides REST APIs to manage student information and their associated courses.

It allows users to:
- Create new student records.
- Retrieve all students or a particular student.
- Update existing student details.
- Delete student records.
- Search students by name and email.
- Sort and paginate student records.
- Manage student-course relationships.
- Validate student information.
- Secure API endpoints using authentication.

## 2. Objectives

- Understand RESTful web services using Spring Boot.
- Implement CRUD operations using HTTP methods.
- Connect Spring Boot with a MySQL database.
- Perform database operations using Spring Data JPA.
- Understand entity relationships.
- Implement input validation and exception handling.
- Test REST APIs using cURL and automated testing.
- Implement authentication using Spring Security.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Java 17 | Programming language |
| Spring Boot | Backend application framework |
| Spring Web MVC | REST API development |
| Spring Data JPA | Database operations |
| Hibernate | Object-relational mapping |
| MySQL | Relational database |
| Jakarta Validation | Input validation |
| Spring Security | Authentication |
| Maven | Dependency management |
| JUnit 5 | Unit testing |
| MockMvc | API testing |
| cURL | HTTP request testing |
| IntelliJ IDEA | Development environment |

## 4. Project Structure

```text
student-management/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/ucs067/student_management/
│   │   │       ├── config/
│   │   │       │   └── SecurityConfig.java
│   │   │       ├── controller/
│   │   │       │   └── HelloController.java
│   │   │       ├── exception/
│   │   │       │   └── GlobalExceptionHandler.java
│   │   │       ├── repository/
│   │   │       │   ├── StudentRepository.java
│   │   │       │   └── CourseRepository.java
│   │   │       ├── Student.java
│   │   │       ├── Course.java
│   │   │       └── StudentManagementApplication.java
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│       └── java/
│           └── StudentManagementApplicationTests.java
│
├── .gitignore
├── pom.xml
├── mvnw
├── mvnw.cmd
└── README.md
```

## 5. Features and Functionalities

### 5.1 Student CRUD Operations

- Create student records using POST.
- Retrieve student information using GET.
- Update student information using PUT.
- Delete student records using DELETE.
- Retrieve students by their ID.

### 5.2 MySQL Database Integration

- Connect Spring Boot with MySQL.
- Store student records permanently.
- Use Hibernate for database table management.
- Perform database operations through Spring Data JPA.

### 5.3 Searching, Sorting and Pagination

- Search students by exact name.
- Search students using partial names.
- Search students by email.
- Retrieve records using pagination.
- Sort student records by name.

### 5.4 Student-Course Relationship

Implemented a One-to-Many relationship:

One Student → Many Courses.

A student can have multiple courses, and each course belongs to a student.

### 5.5 Input Validation

Implemented validation using:
- `@NotBlank`
- `@Email`
- `@Valid`

Invalid student information is rejected with appropriate error messages.

### 5.6 Exception Handling

Implemented centralized exception handling using:
- `@RestControllerAdvice`
- `@ExceptionHandler`

### 5.7 API Security

Implemented Spring Security with HTTP Basic Authentication to protect student and course endpoints.

## 6. Prerequisites

Before running the application, install:

1. Java Development Kit (JDK 17).
2. MySQL Server 8.x.
3. IntelliJ IDEA or VS Code.
4. Maven (the included Maven Wrapper can also be used).

## 7. Database Setup

### Step 1: Start MySQL

Open Command Prompt and execute:

```sql
mysql -u root -p
```

Enter your MySQL password.

### Step 2: Create the Database

```sql
CREATE DATABASE studentdb;
```

### Step 3: Verify the Database

```sql
SHOW DATABASES;
```

Make sure `studentdb` appears in the database list.

### Step 4: Configure Database Connection

Open `src/main/resources/application.properties`.

The application uses the following configuration:

```properties
spring.application.name=student-management
server.port=8081

spring.datasource.url=${DB_URL:jdbc:mysql://localhost:3306/studentdb}
spring.datasource.username=${DB_USERNAME:root}
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.security.user.name=${APP_SECURITY_USERNAME:admin}
spring.security.user.password=${APP_SECURITY_PASSWORD}
```

Set your database and security passwords through environment variables before running the application.

**Important:** Never upload actual passwords or sensitive credentials to a public GitHub repository.

## 8. How to Run the Application

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the Project

Open the downloaded project in IntelliJ IDEA or VS Code.

### Step 3: Configure Environment Variables

For Windows PowerShell:

```powershell
$env:DB_USERNAME = "root"
$env:DB_PASSWORD = "your_mysql_password"
$env:APP_SECURITY_USERNAME = "admin"
$env:APP_SECURITY_PASSWORD = "your_strong_password"
```

Replace the example passwords with your own credentials.

### Step 4: Run the Application

Using Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

Alternatively, run `StudentManagementApplication.java` from IntelliJ IDEA.

### Step 5: Access the Application

The application runs at:

```text
http://localhost:8081
```

Public endpoint:

```text
http://localhost:8081/hello
```

Other student and course endpoints require authentication.

## 9. REST API Endpoints

Base URL: `http://localhost:8081`

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/hello` | Display greeting message |
| GET | `/student` | Retrieve sample student |
| POST | `/students` | Add a new student |
| GET | `/students` | Retrieve all students |
| GET | `/students/{id}` | Retrieve student by ID |
| PUT | `/students/{id}` | Update student |
| DELETE | `/students/{id}` | Delete student |
| GET | `/students/search/name/{name}` | Search by exact name |
| GET | `/students/search/name/contains/{keyword}` | Search by partial name |
| GET | `/students/search/email/{email}` | Search by email |
| GET | `/students/page?page=0&size=5` | Pagination |
| GET | `/students/sort/name` | Sort by name |
| GET | `/courses` | Retrieve all courses |
| POST | `/students/{studentId}/courses` | Add a course to a student |

### Example API Requests

**1. Retrieve all students**

```bash
curl -u admin:your_password http://localhost:8081/students
```

**2. Add a student**

```bash
curl -X POST http://localhost:8081/students -u admin:your_password -H "Content-Type: application/json" -d "{\"name\":\"Rahul\",\"email\":\"rahul@example.com\"}"
```

**3. Retrieve student by ID**

```bash
curl -u admin:your_password http://localhost:8081/students/1
```

**4. Update student**

```bash
curl -X PUT http://localhost:8081/students/1 -u admin:your_password -H "Content-Type: application/json" -d "{\"name\":\"Rahul Sharma\",\"email\":\"rahul.sharma@example.com\"}"
```

**5. Delete student**

```bash
curl -X DELETE http://localhost:8081/students/1 -u admin:your_password
```

**6. Search student by name**

```bash
curl -u admin:your_password http://localhost:8081/students/search/name/Rahul
```

**7. Pagination**

```bash
curl -u admin:your_password "http://localhost:8081/students/page?page=0&size=5"
```

**8. Sorting**

```bash
curl -u admin:your_password http://localhost:8081/students/sort/name
```

**9. Test invalid student data**

```bash
curl -X POST http://localhost:8081/students -u admin:your_password -H "Content-Type: application/json" -d "{\"name\":\"\",\"email\":\"not-an-email\"}"
```

Expected result: HTTP 400 Bad Request with validation messages.

## 10. Course Implementation and Lab Experiments

The project was developed progressively through the following experiments.

| Experiment | Concepts Implemented |
|---|---|
| Experiment 1 | Installation and Setup of required tools for SpringBoot Project |
| Experiment 2 | Basic operations and Endpoints checking |
| Experiment 3 | Student model, ArrayList, REST API and CRUD operations |
| Experiment 4 | MySQL connection, JPA Entity, StudentRepository and database integration |
| Experiment 5 | Derived query methods, searching, pagination and sorting |
| Experiment 6 | One-to-Many Student-Course relationship using JPA |
| Experiment 7 | Input validation using @Valid, @NotBlank, @Email and centralized exception handling |
| Experiment 8 | REST API testing using cURL, HTTP status codes, JUnit and MockMvc |
| Experiment 9 | Spring Security and HTTP Basic Authentication |

## 11. Key Concepts Learned

Through this project, the following concepts were practised:

1. RESTful web services and HTTP methods.
2. CRUD operations and JSON data handling.
3. Spring Boot application architecture.
4. Dependency Injection and constructor injection.
5. JPA Entity mapping and Hibernate.
6. Spring Data JPA repositories.
7. MySQL database connectivity.
8. Derived query methods.
9. Pagination and sorting.
10. One-to-Many and Many-to-One relationships.
11. Input validation and exception handling.
12. HTTP status codes and API testing.
13. JUnit and MockMvc automated testing.
14. Authentication using Spring Security.

## 12. Learning Outcomes

After completing this project, the following skills were developed:

- Ability to develop REST APIs using Spring Boot.
- Understanding of database connectivity and persistence.
- Ability to implement CRUD operations.
- Understanding of ORM and JPA relationships.
- Ability to perform searching, pagination and sorting.
- Knowledge of validating user input.
- Ability to handle application exceptions.
- Experience testing APIs using cURL and MockMvc.
- Understanding of authentication and API security.
- Experience organizing a Java backend application using layered architecture.

## 13. Future Enhancements

The project can be extended with:

- Role-based authorization for Admin and Students.
- JWT-based authentication.
- Frontend integration using React or HTML, CSS and JavaScript.
- Improved API documentation using Swagger/OpenAPI.
- More comprehensive automated tests.
- Student registration and login functionality.

## 14. Repository Information

**Project:** Student Management System  
**Language:** Java  
**Framework:** Spring Boot  
**Database:** MySQL  
**Build Tool:** Maven  
**Course:** Enterprise Java Lab

## 15. Author

**Name:** Pandanaboina Premraju 
**Institution:** IIIT Sonepat  
**Department:** Computer Science and Engineering  
**Project:** Student Management System

