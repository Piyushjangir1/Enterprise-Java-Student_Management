# Student Management REST API

A Spring Boot RESTful web application to manage students and their enrolled courses using Spring Web MVC, Spring Data JPA, MySQL, Jakarta Bean Validation, JUnit/MockMvc, and Spring Security.

---

## Tech Stack

- **Language:** Java 17+
- **Framework:** Spring Boot `4.1.1`
- **Web Layer:** Spring Web MVC (`spring-boot-starter-webmvc`)
- **Persistence:** Spring Data JPA / Hibernate (`spring-boot-starter-data-jpa`) + MySQL (`mysql-connector-j`)
- **Validation:** Jakarta Bean Validation (`spring-boot-starter-validation`)
- **Security:** Spring Security (`spring-boot-starter-security`) — HTTP Basic Authentication
- **Testing:** JUnit 5 & Spring `MockMvc` (`spring-boot-starter-webmvc-test`)
- **Build Tool:** Apache Maven (`mvnw` / `mvnw.cmd`)

---

## Project Structure

```text
src/
├── main/
│   ├── java/com/example/ucs067/studentmanagement/
│   │   ├── StudentManagementApplication.java   # Main Spring Boot entry point
│   │   ├── Student.java                        # Student JPA entity & validation rules
│   │   ├── Course.java                         # Course JPA entity (Many-to-One with Student)
│   │   ├── config/
│   │   │   └── SecurityConfig.java             # HTTP Basic security & endpoint rules
│   │   ├── controller/
│   │   │   └── HelloController.java            # REST API endpoints for students & courses
│   │   ├── exception/
│   │   │   └── GlobalExceptionHandler.java     # Centralized 400 validation error handler
│   │   └── repository/
│   │       ├── StudentRepository.java          # Student CRUD, search, pagination & sorting
│   │       └── CourseRepository.java           # Course CRUD repository
│   └── resources/
│       └── application.properties              # Server port, MySQL & security config
└── test/
    └── java/com/example/ucs067/studentmanagement/
        └── StudentManagementApplicationTests.java # Automated JUnit & MockMvc tests
```

---

## Implementation Steps (Experiments 1–9)

### Experiments 1 & 2 — Setup, Core Concepts & Project Initialization
- Installed required tools (JDK, IntelliJ IDEA, Maven, MySQL, and cURL).
- Created the Spring Boot project (`student-management`) on port `8081` with basic `/hello` and `/student` endpoints in `HelloController`.

### Experiment 3 — In-Memory REST CRUD API
- Added constructors and getters/setters to `Student.java` to support JSON serialization/deserialization.
- Implemented `GET /students`, `GET /students/{id}`, `POST /students`, `PUT /students/{id}`, and `DELETE /students/{id}` using an in-memory `ArrayList<Student>` with `ResponseEntity` for `200 OK` and `404 Not Found` responses.

### Experiment 4 — MySQL & Spring Data JPA Persistence
- Created the `studentdb` database in MySQL and added `spring-boot-starter-data-jpa` and `mysql-connector-j` to `pom.xml`.
- Configured `spring.datasource.*` and Hibernate (`ddl-auto=update`, `show-sql=true`) in `application.properties`.
- Converted `Student` to a JPA `@Entity` mapped to the `students` table, created `StudentRepository extends JpaRepository<Student, Integer>`, and replaced the in-memory list in `HelloController` with database-backed persistence.

### Experiment 5 — Derived Queries, Pagination & Sorting
- Added derived query methods in `StudentRepository`: `findByName`, `findByNameContaining`, and `findByEmail`.
- Exposed search endpoints (`/students/search/name/{name}`, `/students/search/name/contains/{keyword}`, `/students/search/email/{email}`).
- Added pagination (`/students/page` using `Pageable`) and alphabetical sorting (`/students/sort/name` using `Sort.by("name")`).

### Experiment 6 — One-to-Many Relationship (`Student` ↔ `Course`)
- Created `Course.java` (`@Entity` with auto-generated `id`, `courseName`, `credits`, and `@ManyToOne Student student`) and `CourseRepository`.
- Added `@OneToMany(mappedBy = "student", cascade = CascadeType.ALL, orphanRemoval = true)` to `Student.java`.
- Resolved circular JSON serialization using `@JsonManagedReference` (`Student`) and `@JsonBackReference` (`Course`).
- Added `GET /courses` and `POST /students/{studentId}/courses` in `HelloController`.

### Experiment 7 — Input Validation & Global Exception Handling
- Added `spring-boot-starter-validation` to `pom.xml`.
- Added validation annotations (`@NotBlank`, `@Email`) on `Student` fields and `@Valid` on `POST` and `PUT` request bodies in `HelloController`.
- Created `GlobalExceptionHandler` (`@RestControllerAdvice`) with `@ExceptionHandler(MethodArgumentNotValidException.class)` to return clean field-level `400 Bad Request` JSON messages.

### Experiment 8 — Database `AUTO_INCREMENT` Fix, cURL & Automated Testing
- Updated the MySQL `students.id` column to `INT NOT NULL AUTO_INCREMENT` (temporarily dropping and restoring the `course` foreign key constraint) and switched `Student.id` to `Integer` with `@GeneratedValue(strategy = GenerationType.IDENTITY)`.
- Updated `HelloController` `/student` constructor usage and verified full CRUD operations via `curl`.
- Added automated JUnit 5 + `MockMvc` tests in `StudentManagementApplicationTests` for context loading, `GET /hello`, and `400 Bad Request` validation on `POST /students`.

### Experiment 9 — Basic Authentication with Spring Security
- Added `spring-boot-starter-security` to `pom.xml` and configured local credentials (`admin` / `admin123`) in `application.properties`.
- Created `SecurityConfig` (`@Configuration`) defining a `SecurityFilterChain` that keeps `GET /hello` public, protects all other endpoints (`/students/**`, `/courses`), disables CSRF for stateless API `curl` requests, and enables HTTP Basic authentication (`httpBasic(withDefaults())`).
- Updated `StudentManagementApplicationTests` to include HTTP Basic credentials when testing protected endpoints.

---

## How to Run the Application

### 1. Prerequisites
- **Java 17+**
- **MySQL** running on `localhost:3307` (or update `spring.datasource.url`, `username`, and `password` in `src/main/resources/application.properties`)

### 2. Database Setup
Log in to MySQL and create the database:
```sql
CREATE DATABASE IF NOT EXISTS studentdb;
```

### 3. Start the Application
Run from the project root directory:

**Windows (CMD / PowerShell):**
```cmd
mvnw.cmd spring-boot:run
```

**macOS / Linux:**
```bash
./mvnw spring-boot:run
```

The server starts on **`http://localhost:8081`**.

### 4. Run Automated Tests
```cmd
mvnw.cmd test
```
*(Or `./mvnw test` on macOS/Linux.)*

---

## API Endpoints & Quick Testing

- **Public:** `GET /hello` (no authentication required)
- **Protected:** All `/students/**` and `/courses` endpoints require HTTP Basic auth (`admin` / `admin123`)

| Method | Endpoint | Description | Auth |
| :--- | :--- | :--- | :--- |
| `GET` | `/hello` | Returns `"Hello, Spring Boot!"` | No |
| `GET` | `/students` | List all students with courses | Yes |
| `GET` | `/students/{id}` | Get student by ID (`404` if missing) | Yes |
| `POST` | `/students` | Create student (validated JSON) | Yes |
| `PUT` | `/students/{id}` | Update student name & email | Yes |
| `DELETE` | `/students/{id}` | Delete student by ID | Yes |
| `GET` | `/students/search/name/{name}` | Search by exact name | Yes |
| `GET` | `/students/search/name/contains/{keyword}` | Search by partial name | Yes |
| `GET` | `/students/search/email/{email}` | Search by email | Yes |
| `GET` | `/students/page?page=0&size=2` | Paginated students | Yes |
| `GET` | `/students/sort/name` | Students sorted by name | Yes |
| `GET` | `/courses` | List all courses | Yes |
| `POST` | `/students/{studentId}/courses` | Assign a course to a student | Yes |

### Sample `curl` Commands (Windows CMD)
```cmd
:: Public endpoint (200 OK)
curl -i http://localhost:8081/hello

:: Protected endpoint without credentials (401 Unauthorized)
curl -i http://localhost:8081/students

:: Protected endpoint with credentials (200 OK)
curl -i -u admin:admin123 http://localhost:8081/students

:: Create a student (200 OK)
curl -i -u admin:admin123 -X POST http://localhost:8081/students -H "Content-Type: application/json" -d "{\"name\":\"Karan Verma\",\"email\":\"karan@example.com\"}"

:: Update a student (200 OK)
curl -i -u admin:admin123 -X PUT http://localhost:8081/students/1 -H "Content-Type: application/json" -d "{\"name\":\"Karan Sharma\",\"email\":\"karan.sharma@example.com\"}"

:: Delete a student (200 OK)
curl -i -u admin:admin123 -X DELETE http://localhost:8081/students/1
```

---

## Key Concepts & Learning Outcomes

- **REST API Design & HTTP Semantics:** Building CRUD endpoints with Spring Web MVC and returning proper HTTP status codes (`200`, `400`, `401`, `404`).
- **Database Persistence & ORM:** Connecting Spring Boot to MySQL, modeling entities with JPA, using derived queries, pagination, sorting, and managing `@OneToMany` / `@ManyToOne` foreign-key relationships.
- **Validation & Error Handling:** Validating request payloads with `@Valid` and Jakarta annotations and formatting clean error responses via `@RestControllerAdvice`.
- **API & Automated Testing:** Testing live endpoints from the command line with `curl` and writing automated integration tests with JUnit 5 and `MockMvc`.
- **API Security:** Securing REST endpoints using Spring Security's `SecurityFilterChain`, selective route authorization, and HTTP Basic authentication.

---

## What I Learnt Throughout This Project

1. **How backend layers work together:** Tracing requests from `SecurityFilterChain` → `@RestController` → `@Valid` / `GlobalExceptionHandler` → `JpaRepository` → MySQL made the full lifecycle of a Spring Boot API clear.
2. **Keeping JPA entities and MySQL schemas in sync:** Updating `students.id` to `AUTO_INCREMENT` while preserving the foreign key taught me that Hibernate `ddl-auto=update` does not automatically fix every existing column constraint, so entity `@Id`/`@GeneratedValue` definitions and SQL tables must match.
3. **Handling bidirectional JSON serialization:** Using `@JsonManagedReference` and `@JsonBackReference` prevents infinite loops when serializing `Student` and `Course` together.
4. **How security changes automated tests:** Adding Spring Security immediately turned unauthenticated `MockMvc` tests on `POST /students` from `400` into `401`, showing why tests must supply valid authentication headers once endpoints are protected.
5. **Form Login vs. HTTP Basic in Spring Security:** Defining a custom `SecurityFilterChain` with only `.httpBasic(withDefaults())` replaces Spring Security's default `/login` page (so `/login` returns `404` when authenticated), allowing REST clients and `curl` to authenticate cleanly via HTTP Basic headers.
