# E-commerce microservices

[![CI](https://github.com/akorovai/e-commerce-application/actions/workflows/ci.yml/badge.svg)](https://github.com/akorovai/e-commerce-application/actions/workflows/ci.yml)

The backend of an online store, split into separate services for customers, products, orders, payments and notifications.

**Stack:** Java 17 · Spring Boot 3 · Spring Cloud (Gateway, Config, Eureka, OpenFeign) · Kafka · PostgreSQL · MongoDB · Flyway · Keycloak · Zipkin · Docker Compose

## Architecture

```mermaid
flowchart LR
    client([Client]) --> gateway["Gateway<br/>checks the Keycloak JWT"]
    keycloak[Keycloak] -.-> gateway

    gateway --> customer[Customer]
    gateway --> product[Product]
    gateway --> order[Order]
    gateway --> payment[Payment]

    order --> customer
    order --> product
    order --> payment
    order -->|order-topic| kafka{{Kafka}}
    payment -->|payment-topic| kafka
    kafka --> notification[Notification]

    customer --> mongo[(MongoDB)]
    notification --> mongo
    notification --> mail[/MailDev/]
    product --> pg[(PostgreSQL)]
    order --> pg
    payment --> pg
```

| Service | Port | Storage |
|---|---|---|
| `gateway` | 8222 | - |
| `customer` | 8090 | MongoDB |
| `product` | 8050 | PostgreSQL, Flyway migrations |
| `order` | 8070 | PostgreSQL |
| `payment` | 8060 | PostgreSQL |
| `notification` | 8040 | MongoDB |
| `config-server` | 8888 | - |
| `discovery` | 8761 | - |

### Placing an order

1. The order service checks that the customer exists and takes the products from stock.
2. It saves the order with its lines and requests the payment.
3. The order and payment services each publish a message to Kafka.
4. The notification service stores both messages and sends the emails.

## Quick start

You need JDK 17, Maven and Docker.

1. Clone the repository and set the passwords:

    ```bash
    git clone https://github.com/akorovai/e-commerce-application.git
    cd e-commerce-application
    cp .env.example .env      # then fill it in
    ```

2. Start the infrastructure and create the databases:

    ```bash
    docker compose up -d
    set -a; source .env; set +a
    for db in product order payment; do
      docker exec ms_pg_sql createdb -U "$POSTGRES_USER" "$db"
    done
    ```

3. In Keycloak (`http://localhost:9098`), create a realm named `micro-services` and a client for getting tokens. The gateway needs this realm.

4. Start the services. Each one runs in its own terminal, with the variables from `.env` loaded. Start `config-server` first, then `discovery`, then the others in any order:

    ```bash
    set -a; source .env; set +a
    cd services/config-server
    mvn spring-boot:run
    ```

Requests go through the gateway at `http://localhost:8222` with an `Authorization: Bearer <token>` header.

Useful pages: Eureka `http://localhost:8761`, Zipkin `http://localhost:9411`, MailDev `http://localhost:1080`.

## API

#### Product Service

1. **Create Product**
    - **Method:** `POST /api/v1/products`
    - **Request Body:** `ProductRequest` (with product details)
    - **Response:** `Integer` (ID of the created product)

2. **Purchase Products**
    - **Method:** `POST /api/v1/products/purchase`
    - **Request Body:** `List<ProductPurchaseRequest>` (list of products to purchase)
    - **Response:** `List<ProductPurchaseResponse>` (details of purchased products)

3. **Find Product by ID**
    - **Method:** `GET /api/v1/products/{product-id}`
    - **Path Variable:** `product-id` (ID of the product)
    - **Response:** `ProductResponse` (details of the product)

4. **Find All Products**
    - **Method:** `GET /api/v1/products`
    - **Response:** `List<ProductResponse>` (list of all products)

---

#### Payment Service

1. **Create Payment**
    - **Method:** `POST /api/v1/payments`
    - **Request Body:** `PaymentRequest` (payment details)
    - **Response:** `Integer` (ID of the created payment)

---

#### Order Service

1. **Create Order**
    - **Method:** `POST /api/v1/orders`
    - **Request Body:** `OrderRequest` (order details including customer ID and product list)
    - **Response:** `Integer` (ID of the created order)

2. **Find All Orders**
    - **Method:** `GET /api/v1/orders`
    - **Response:** `List<OrderResponse>` (list of all orders)

3. **Find Order by ID**
    - **Method:** `GET /api/v1/orders/{order-id}`
    - **Path Variable:** `order-id` (ID of the order)
    - **Response:** `OrderResponse` (details of the order)

---

#### Customer Service

1. **Create Customer**
    - **Method:** `POST /api/v1/customers`
    - **Request Body:** `CustomerRequest` (customer details)
    - **Response:** `String` (ID of the created customer)

2. **Update Customer**
    - **Method:** `PUT /api/v1/customers`
    - **Request Body:** `CustomerRequest` (customer details to update)
    - **Response:** `Void` (status of the update)

3. **Find All Customers**
    - **Method:** `GET /api/v1/customers`
    - **Response:** `List<CustomerResponse>` (list of all customers)

4. **Check if Customer Exists**
    - **Method:** `GET /api/v1/customers/exists/{customer-id}`
    - **Path Variable:** `customer-id` (ID of the customer)
    - **Response:** `Boolean` (true if the customer exists, otherwise false)

5. **Find Customer by ID**
    - **Method:** `GET /api/v1/customers/{customer-id}`
    - **Path Variable:** `customer-id` (ID of the customer)
    - **Response:** `CustomerResponse` (details of the customer)

6. **Delete Customer**
    - **Method:** `DELETE /api/v1/customers/{customer-id}`
    - **Path Variable:** `customer-id` (ID of the customer)
    - **Response:** `Void` (status of the deletion)

---

#### Notification Consumer (Kafka)

##### Kafka Listeners

1. **Consume Payment Success Notifications**
    - **Topic:** `payment-topic`
    - **Action:** Save notification to the database and send a payment success email

2. **Consume Order Confirmation Notifications**
    - **Topic:** `order-topic`
    - **Action:** Save notification to the database and send an order confirmation email
