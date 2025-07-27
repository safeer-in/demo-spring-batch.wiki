# File Processor - Spring Boot Project

A Spring Boot 3.5.4 application that processes transaction data using Spring Batch, provides REST APIs, and uses H2 in-memory database for persistence.

---

##  Features

-  **Spring Boot 3.5.4**
-  **Spring Batch**: Reads and persists transaction records from flat files
-  **Authentication**: Using Spring Security (Basic Auth)
-  **H2 Database**: Lightweight and in-memory database for testing/demo
-  **MapStruct**: Type-safe and fast DTO mapping
-  **Optimistic Locking**: Handles concurrent updates using `@Version`
-  **Scheduled Job Execution**: Daily batch run at midnight via `@Scheduled`

---

## Project Structure

```
src/main/java/com/example/fileprocessor/
    -- controller/        # REST APIs
    -- service/           # Business logic
    -- job/               # Batch job config
    -- entity/            # JPA entities
    -- exception/         # Global Exception Handler
    -- domain/            # DTOs
    -- mapper/            # MapStruct interfaces
    -- repository/        # JPA repositories
    -- response/          # Response Wrapper
    -- config/            # App configuration
    FileprocessorApplication.java
src/main/resources/
   -- application.properties
   -- dataSource.txt     # Input file
```

---

## API Endpoints

| Method | Endpoint                    | Description                  |
|--------|-----------------------------|------------------------------|
| GET    | `{base_url}/api/files`      | Get transactions (paginated)|
| PUT    | `{base_url}/api/files/{id}` | Update transaction desc      |

    base_url : http://localhost:8080 
    Basic Auth with username and password needed. (use following for Demo purpose)
        - username  : user
        - password  : password

---

## H2 Console

    URL: http://localhost:8080/h2-console/
    Username: admin
    Password: password


## Build and Run

### Prerequisites

- Java 17+
- Maven 3.6+

### Build

```bash
mvn clean install
```

### Run

```bash
mvn spring-boot:run
```

Or

```bash
java -jar target/fileprocessor-0.0.1-SNAPSHOT.jar
```

---

## Scheduled Job

The Spring Batch job runs **daily at midnight** and reads `dataSource.txt` to load transactions into the DB.

```java
@Scheduled(cron = "0 0 0 * * *") // Midnight daily
```

---

## Sample Data (`dataSource.txt`)

```
accountNumber|trxAmount|description|trxDate|trxTime|customerId
1234567890|1000.50|First Transaction|2024-01-01|12:00:00|101
9876543210|500.75|Second Transaction|2024-01-02|14:30:00|102
```
### Class Diagram (Spring Batch)
<img width="1028" height="466" alt="batch-activity-diagram-file-processor" src="https://github.com/user-attachments/assets/b6aac303-6f73-457f-8daa-7666ab1db112" />

### Activity Diagram (Batch Job Execution)
<img width="633" height="1080" alt="image" src="https://github.com/user-attachments/assets/b65eb58e-73de-463b-82bd-1e158f610795" />

### API Interaction Diagram (REST Layer)
<img width="861" height="574" alt="image" src="https://github.com/user-attachments/assets/90018321-ce6a-4a66-8c36-9578bcfc0ef0" />

### Activity Diagram (Batch Job Execution)
<img width="537" height="588" alt="image" src="https://github.com/user-attachments/assets/d00ee8d0-8976-498f-a7ed-4c531ee884f0" />



