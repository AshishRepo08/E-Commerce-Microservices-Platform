# E-Commerce Microservices Platform

A Spring Boot microservices-based e-commerce platform demonstrating product catalog, order processing, inventory checks, authentication, asynchronous notifications, and observability.

![Architecture Overview](Design.png)

## Architecture

The platform consists of five application services and supporting infrastructure:

| Service | Responsibility | Default Port | Data Store |
|---|---|---:|---|
| API Gateway | Routes public requests, OAuth2 resource-server security, Swagger aggregation, and circuit breaking | `9000` | - |
| Product Service | Creates and retrieves products | `8080` | MongoDB |
| Order Service | Places orders, checks inventory, publishes order events | `8088` | MySQL |
| Inventory Service | Reports whether a SKU and quantity are in stock | `8082` | MySQL |
| Notification Service | Consumes order events and sends email notifications | `8083` | Kafka / SMTP |

Supporting infrastructure includes:

- Apache Kafka, ZooKeeper, Kafka UI, and Confluent Schema Registry
- MongoDB
- MySQL
- Keycloak
- Loki, Prometheus, Tempo, Zipkin, and Grafana

## Technology Stack

- Java 21
- Spring Boot 3 and Spring Cloud
- Spring Data MongoDB and Spring Data JPA
- Flyway
- Apache Kafka and Avro
- Confluent Schema Registry
- Spring Security OAuth2 / Keycloak
- Resilience4j
- SpringDoc OpenAPI / Swagger
- Micrometer, Brave, Prometheus, Loki, Tempo, and Grafana
- Maven
- Docker and Docker Compose
- Testcontainers

## API Endpoints

When the API Gateway is running on port `9000`, use these routes:

| Method | Gateway URL | Service Endpoint | Description |
|---|---|---|---|
| `POST` | `/api/product` | `/api/product` | Create a product |
| `GET` | `/api/product` | `/api/product` | Get all products |
| `POST` | `/api/order` | `/api/order` | Place an order |
| `GET` | `/api/inventory?skuCode={sku}&quantity={qty}` | `/api/inventory?skuCode={sku}&quantity={qty}` | Check inventory |

The gateway exposes aggregated API documentation at:

```text
http://localhost:9000/swagger-ui.html
```

![Swagger API Snapshot](Swagger%20Snapshot.png)

## Prerequisites

- Java 21
- Maven 3.8 or newer
- Docker Desktop
- Docker Compose

## Running the Project

### 1. Start the infrastructure

Each service has its own Docker Compose configuration.

Start MongoDB:

```powershell
cd product-service
docker compose up -d
```

Start the inventory database:

```powershell
cd ../inventory-service
docker compose up -d
```

Start MySQL and Kafka infrastructure:

```powershell
cd ../order-service
docker compose up -d
```

Start Keycloak and observability infrastructure:

```powershell
cd ../api-gateway
docker compose up -d
```

### 2. Configure service credentials

Update the local Spring configuration before running the services:

- Replace database credentials in `order-service/src/main/resources/application.properties`.
- Replace database credentials in `inventory-service/src/main/resources/application.properties`.
- Replace MongoDB credentials in `product-service/src/main/resources/application.properties`.
- Replace Mailtrap or SMTP credentials in `notification-service/src/main/resources/application.properties`.

For local development, the database hosts and ports are:

| Resource | Host | Port |
|---|---|---:|
| Product MongoDB | `localhost` | `27017` |
| Inventory MySQL | `localhost` | `3316` |
| Order MySQL | `localhost` | `3307` |
| Kafka | `localhost` | `9092` |
| Schema Registry | `localhost` | `8085` |
| Keycloak | `localhost` | `8181` |
| Kafka UI | `localhost` | `8086` |

### 3. Generate Avro classes

The order and notification services generate Java classes from Avro schemas. Build them before starting an application:

```powershell
cd order-service
./mvnw clean install

cd ../notification-service
./mvnw clean install
```

### 4. Start the application services

Open a terminal for each service and run:

```powershell
cd product-service
./mvnw spring-boot:run
```

```powershell
cd inventory-service
./mvnw spring-boot:run
```

```powershell
cd order-service
./mvnw spring-boot:run
```

```powershell
cd notification-service
./mvnw spring-boot:run
```

```powershell
cd api-gateway
./mvnw spring-boot:run
```

On Windows with the Maven Wrapper, use `mvnw.cmd` if `./mvnw` is not executable:

```powershell
.\mvnw.cmd spring-boot:run
```

## Service URLs

| Component | URL |
|---|---|
| API Gateway | http://localhost:9000 |
| Product Swagger | http://localhost:8080/swagger-ui.html |
| Inventory Swagger | http://localhost:8082/swagger-ui.html |
| Order Swagger | http://localhost:8088/swagger-ui.html |
| Keycloak | http://localhost:8181 |
| Kafka UI | http://localhost:8086 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |
| Loki | http://localhost:3100 |

## Order Flow

1. A client creates a product through the product service.
2. The client places an order through the API Gateway.
3. The order service synchronously calls the inventory service.
4. When the order is valid, the order service stores it and publishes an `order-placed` Avro event to Kafka.
5. The notification service consumes the event and sends an email.

## Testing

The services include unit and integration test support with Spring Boot Test and Testcontainers.

Run tests for an individual service:

```powershell
cd product-service
./mvnw test
```

Or run tests for each service separately by changing to its directory and executing `./mvnw test`.

## Configuration Notes

- The API Gateway routes orders to `http://localhost:8081`, while `order-service/application.properties` configures port `8088`. Keep the gateway route and order-service port aligned during local startup.
- The API Gateway can forward Swagger requests for the product, order, and inventory services.
- Resilience4j circuit breakers protect gateway routes and provide the `/fallbackRoute` fallback response.
- Database initialization and schema changes are managed with SQL scripts and Flyway.
- `.gitignore` rules should prevent local database volumes, build outputs, IDE files, and environment-specific secrets from being committed.

## Security

Do not commit real database passwords, Keycloak credentials, Kafka credentials, SMTP credentials, or API keys.

The repository uses local-development placeholders and should be configured with environment variables or an external secret manager for deployed environments.
