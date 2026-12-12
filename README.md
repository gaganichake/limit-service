# Limits Service

A Spring Boot microservice that exposes configurable minimum and maximum limits over a REST endpoint. Its configuration can come from a local properties file or, preferably, from a central **Spring Cloud Config Server**, so you can change limits per environment without rebuilding the service.

## Features

- **REST API**: `GET /limits` returns the current `minimum` and `maximum` values as JSON.
- **Type-safe configuration**: values are bound from the `limits-service.*` properties through `@ConfigurationProperties`.
- **Centralized configuration**: connects to a Spring Cloud Config Server at `http://localhost:8888` on startup.
- **Graceful fallback**: the config server import is `optional:`, so if the server is unreachable the service still starts and uses the local defaults in `application.properties`.
- **Profile support**: the active profile (`dev` by default) selects which environment's configuration the config server returns.
- **Actuator**: Spring Boot Actuator is included for health checks (`/actuator/health`).
- **DevTools**: automatic restart during local development.

## Tech stack

| Component            | Version    |
|----------------------|------------|
| Java                 | 1.8 (compile target); JRE 17 in the Docker image |
| Spring Boot          | 2.6.6      |
| Spring Cloud         | 2021.0.1   |
| Build tool           | Maven (wrapper included) |

## Project structure

```
src/main/java/com/gagan/microservices/limitservice
├── LimitServiceApplication.java      # Spring Boot entry point
├── bean/Limits.java                  # Response model (minimum, maximum)
├── configuration/Configuration.java  # Binds limits-service.* properties
└── controller/LimitsController.java  # GET /limits endpoint
src/main/resources/application.properties
```

## Configuration

`src/main/resources/application.properties`:

```properties
spring.application.name=limits-service
spring.config.import=optional:configserver:http://localhost:8888
spring.profiles.active=dev
limits-service.minimum=1
limits-service.maximum=999
```

| Property                   | Description                                                                 | Default                  |
|----------------------------|-----------------------------------------------------------------------------|--------------------------|
| `spring.application.name`  | Name the config server uses to look up this service's files                | `limits-service`         |
| `spring.config.import`     | Location of the Spring Cloud Config Server                                  | `http://localhost:8888`  |
| `spring.profiles.active`   | Active profile, used to pick environment-specific configuration           | `dev`                    |
| `limits-service.minimum`   | Minimum limit (local fallback)                                              | `1`                      |
| `limits-service.maximum`   | Maximum limit (local fallback)                                              | `999`                    |

The service runs on Spring Boot's default port, **8080**.

### Order of precedence

When the config server is reachable, its values override the local file. For the `dev` profile it resolves, from highest to lowest priority:

1. `limits-service-dev.properties` in the config repository
2. `limits-service.properties` in the config repository
3. Local `application.properties`

## Getting started

### Prerequisites

- JDK 8 or later
- (Optional) A running Spring Cloud Config Server on port `8888`, backed by a Git repository that contains files such as:

  ```properties
  # limits-service.properties
  limits-service.minimum=4
  limits-service.maximum=996
  ```

  ```properties
  # limits-service-dev.properties
  limits-service.minimum=1
  limits-service.maximum=111
  ```

### Build

```bash
./mvnw clean package
```

### Run

```bash
./mvnw spring-boot:run
```

Or run the packaged jar:

```bash
java -jar target/limit-service-0.0.1-SNAPSHOT.jar
```

### Use a different profile

Override the active profile at startup to pull another environment's configuration:

```bash
java -jar target/limit-service-0.0.1-SNAPSHOT.jar --spring.profiles.active=qa
```

You can override any property the same way, for example `--server.port=8081` or `--spring.config.import=optional:configserver:http://config-host:8888`.

### Run tests

```bash
./mvnw test
```

## API

### `GET /limits`

Returns the current limits.

```bash
curl http://localhost:8080/limits
```

Response:

```json
{
  "minimum": 1,
  "maximum": 999
}
```

The values reflect whichever configuration source won (see [Order of precedence](#order-of-precedence)).

### `GET /actuator/health`

```bash
curl http://localhost:8080/actuator/health
```

```json
{ "status": "UP" }
```

## Docker

A multi-stage `Dockerfile` keeps the final image small:

| Stage   | Base image                    | Purpose                                                                 |
|---------|-------------------------------|-------------------------------------------------------------------------|
| Build   | `maven:3.6.1-jdk-8-alpine`    | Runs `mvn clean package` (including tests) to produce `limit-service-0.0.1-SNAPSHOT.jar` |
| Runtime | `eclipse-temurin:17-jre`      | Copies only the jar to `/app.jar` and runs `java -jar /app.jar`          |

The code is compiled for Java 8 and runs unchanged on the Java 17 runtime.

Build and run:

```bash
docker build -t limits-service .
docker run -p 8080:8080 limits-service
```

Inside a container, `localhost:8888` points at the container itself. To reach a config server elsewhere, pass its address:

```bash
docker run -p 8080:8080 \
  -e SPRING_CONFIG_IMPORT=optional:configserver:http://host.docker.internal:8888 \
  limits-service
```
