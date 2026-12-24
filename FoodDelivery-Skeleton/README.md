# Food Delivery Application

A starter skeleton for a Food Delivery REST API built with Java 21 and Spring Boot.

## Tech stack
- Java 21
- Spring Boot
- Maven
- Spring Web
- Spring Data JPA
- MySQL
- Bean Validation
- Lombok (optional)

## Project structure
```text
src/
  main/
    java/com/fooddelivery/
      config/
      controller/
      dto/
      entity/
      repository/
      service/
      FoodDeliveryApplication.java
    resources/
      application.properties
  test/java/com/fooddelivery/
```

## Run in VS Code
1. Install JDK 21 and the VS Code Extension Pack for Java.
2. Install Maven, or use the Maven wrapper if you add one.
3. Open this folder in VS Code.
4. Update MySQL credentials in `src/main/resources/application.properties`, or set `DB_URL`, `DB_USERNAME` and `DB_PASSWORD`.
5. Create the MySQL database:
   ```sql
   CREATE DATABASE food_delivery;
   ```
6. Run `FoodDeliveryApplication.java`, or execute:
   ```bash
   mvn spring-boot:run
   ```

The database connection is configured for local MySQL. If MySQL is not running yet, the application may fail to start; configure a running database first.

## Test endpoints
After the application starts:
- `GET http://localhost:8080/`
- `GET http://localhost:8080/api/health`

## Planned modules
- Customer management
- Restaurant management
- Food item management
- Cart management
- Order management

## First commit
Suggested commit message:
```bash
git add .
git commit -m "Initial commit: Food Delivery application skeleton"
```
