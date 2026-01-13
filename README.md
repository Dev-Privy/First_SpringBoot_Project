# Task 1 — Spring Boot (Browser endpoints)

This repository contains **Task 1** Spring Boot application

---

## Requirements

- Java 17+ (recommended)
- Maven (or use the included Maven Wrapper)

---

## How to run

### Option A — IntelliJ IDEA
1. Open the project in IntelliJ.
2. Run the main class (the one annotated with `@SpringBootApplication`)
3. Open your browser:
    - `http://localhost:8080/`
    - `http://localhost:8080/greeting`


## Endpoints

### `GET /`
Returns a simple text message in the browser.

### `GET /greeting`
Returns a HTML page in the browser (includes a greeting text and an image).

---

## Screenshots (browser use cases)


- Root endpoint (`/`):
 ![img.png](img.png)

- Greeting page default(`/greeting`):
 ![img_2.png](img_2.png)

- Greeting page with parameter(`/greeting?name=Vistula`):
 ![img_1.png](img_1.png)




