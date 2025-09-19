# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build System Commands

This is a Spring Boot application that supports both Maven and Gradle builds:

### Maven Commands
- **Build and run**: `./mvnw spring-boot:run`
- **Package application**: `./mvnw package`
- **Run packaged JAR**: `java -jar target/*.jar`
- **Build Docker image**: `./mvnw spring-boot:build-image`
- **Generate CSS from SCSS**: `./mvnw package -P css`
- **Run tests**: `./mvnw test`
- **Code formatting check**: `./mvnw spring-javaformat:validate`
- **Apply code formatting**: `./mvnw spring-javaformat:apply`

### Gradle Commands  
- **Build and run**: `./gradlew bootRun`
- **Build application**: `./gradlew build`
- **Run tests**: `./gradlew test`
- **Code formatting check**: `./gradlew checkFormat`
- **Apply code formatting**: `./gradlew format`

### Test Applications for Development
- `PetClinicIntegrationTests` - H2 database with Spring Boot DevTools
- `MysqlTestApplication` - MySQL with Testcontainers
- `PostgresIntegrationTests` - PostgreSQL with Docker Compose

### Running Single Tests
- Run specific test class: `./mvnw test -Dtest=OwnerControllerTests` (Maven)
- Run specific test class: `./gradlew test --tests OwnerControllerTests` (Gradle)
- Run tests for specific package: `./mvnw test -Dtest="org.springframework.samples.petclinic.owner.*"`

## Architecture Overview

Spring PetClinic is a sample Spring Boot application demonstrating:

### Technology Stack
- **Framework**: Spring Boot 3.5.0 with Java 17+
- **Web Layer**: Spring MVC with Thymeleaf templates
- **Data Layer**: Spring Data JPA with multiple database support
- **Database**: H2 (default), MySQL, PostgreSQL
- **Caching**: Caffeine cache with Spring Cache abstraction
- **Frontend**: Bootstrap 5.3.6, Font Awesome, custom SCSS
- **Testing**: JUnit 5, Testcontainers, Spring Boot Test

### Package Structure
- `owner/` - Owner and Pet management (owners, pets, visits, pet types)
- `vet/` - Veterinarian management (vets, specialties)
- `system/` - System configuration and web controllers (cache, welcome, crash handler)
- `model/` - Base entity classes and domain model (BaseEntity, NamedEntity, Person)

### Key Components
- **Controllers**: Spring MVC controllers handling web requests
- **Repositories**: Spring Data JPA repositories for data access
- **Entities**: JPA entities with validation annotations
- **Configuration**: Cache configuration, web configuration

## Database Configuration

### Default (H2)
- In-memory database populated at startup
- H2 console: `http://localhost:8080/h2-console`
- Connection URL: `jdbc:h2:mem:<uuid>` (printed at startup)

### MySQL Profile
- Profile: `spring.profiles.active=mysql`
- Docker: `docker compose up mysql`
- Connection: `localhost:3306`, user: `petclinic`, password: `petclinic`

### PostgreSQL Profile  
- Profile: `spring.profiles.active=postgres`
- Docker: `docker compose up postgres`
- Connection: `localhost:5432`, user: `petclinic`, password: `petclinic`

## Development Workflow

### Code Style
- Uses Spring Java Format plugin for consistent formatting
- Checkstyle validation for code quality
- No HTTP URLs allowed (HTTPS enforced via checkstyle)
- EditorConfig: Tab indentation for Java/XML (size 4), space indentation for HTML/SQL/Gradle (size 2)
- Maven profile `css` required for SCSS compilation to CSS

### CSS Development
- SCSS source files in `src/main/scss/`
- Compiled CSS in `src/main/resources/static/resources/css/`
- Bootstrap integration via Maven/npm webjars
- Rebuild CSS: `./mvnw package -P css` (Maven only)

### Testing Strategy
- Unit tests for controllers, validators, formatters
- Integration tests with different database profiles
- Testcontainers for MySQL integration tests
- Docker Compose for PostgreSQL integration tests

## Application Access
- Main application: `http://localhost:8080`
- Actuator endpoints: `http://localhost:8080/actuator`
- H2 console: `http://localhost:8080/h2-console` (H2 profile only)

## Development Tips
- Code formatting MUST be applied before commits: `./mvnw spring-javaformat:apply` or `./gradlew format`
- All commits require signed-off-by trailer: `git commit -s`
- Main entry point: `PetClinicApplication.java`
- Test data populated automatically at startup via `data.sql`
- Docker Compose services available: `docker compose up mysql` or `docker compose up postgres`