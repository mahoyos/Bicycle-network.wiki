**Participants**

* Miguel Hoyos
* Esteban Muriel
* Jerónimo Perez
* Alexander Peláez
* Emanuel Patiño

# 1. Functional Requirements

## 1.1 Bicycles Service

| FR ID | Title | Description |
|-------|-------|-------------|
| FR-01 | Create new bicycle | The system must allow registering a new bicycle with the fields: id, brand, type (Cross / Mountain Bike / Route) and color. |
| FR-02 | List bicycles | The system must display a paginated list of all registered bicycles with their attributes: id, brand, type and color. |
| FR-03 | Get bicycle detail | The system must allow querying the detail of a specific bicycle by its id, returning: id, brand, type and color. |
| FR-04 | Filter bicycles by type | The system must allow filtering the bicycle list by type (Cross / Mountain Bike / Route). |
| FR-05 | Edit bicycle data | The system must allow modifying the data of an existing bicycle: brand, type and color. The id field cannot be modified once registered. |
| FR-06 | Delete bicycle | The system must allow deleting a bicycle from the registry. |
| FR-07 | Protect operations with JWT authentication | All CRUD operations must require authentication. Requests without a valid JWT token must be rejected. |
| FR-08 | Publish bicycle events to message broker | The service must publish events to the RabbitMQ fanout exchange bike.events upon bicycle creation and deletion. Each message must include the event type (bike.created or bike.deleted) and the corresponding bicycle_id, allowing subscribed services to synchronize their own data. |

## 1.2 Events Service

| FR ID        | Title                         | Description |
|-----------|------------------------------|--------|
| FR-09  | Event Registration           | The system shall allow administrators to create events such as cycling tours, routes, or competitions by registering information, including name, description, date, time, starting point, and ending point. |
| FR-10  | Event Consultation           | The system shall allow users to view the list of events scheduled for the year, displaying basic information such as date, event type, and location. |
| FR-11  | Event Editing                | The system shall allow administrators to modify the information of existing events, including date, route, and description. |
| FR-12  | Event Deletion               | The system shall allow administrators to delete events that have been created in the system. |
| FR-13  | Event Registration by Users  | The system shall allow users to register for available events if the user is authenticated. |
| FR-14  | Registration Cancellation   | The system shall allow users to cancel their event registration before the deadline established by the organization. |
| FR-15  | Event Detail View            | The system shall allow users to view detailed information about each event, including a full description, route information, registered participants, and recommendations. |
| FR-16  | Participation History        | The system shall allow users to view their participation history, including events they have attended. |

## 1.3 Auth Service
 
| FR ID  | Title                        | Description |
|--------|------------------------------|-------------|
| FR-17 | User registration            | The system must allow a user to register by providing at least an email address and password, validating that the email is not already registered. |
| FR-18 | Login                        | The system must allow a user to authenticate using email and password, rejecting access on invalid credentials. |
| FR-19 | Password recovery            | The system must allow the user to request password recovery via email, sending a unique temporary token valid for 1 hour. |
| FR-20 | JWT token management         | The system must issue an Access Token (15–60 min) and a Refresh Token (7 days) after successful authentication, supporting token renewal and revocation. |
| FR-21 | Account lockout              | The system must block an account for 15 minutes after 5 consecutive failed login attempts, notifying the user. |
| FR-22 | Google OAuth login           | The system must allow users to authenticate via Google OAuth 2.0, automatically creating an account if the email does not exist. |
 
---
 
## 1.4 Rental Service
 
| FR ID  | Title                        | Description |
|--------|------------------------------|-------------|
| FR-23 | Create rental                | The system must allow creating a new rental associating a user with an available bicycle, recording the start date and time. |
| FR-24 | Finalize rental              | The system must allow finalizing an active rental, recording the end date and time. |
| FR-25 | Manage rental status         | The system must manage rental status: active, finalized, or cancelled. |
| FR-26 | Validate bicycle availability | The system must validate bicycle availability via asynchronous communication through RabbitMQ before confirming a rental. |
| FR-27 | Validate active rental       | The system must verify that a user has no active rental before allowing a new one to be created. |
| FR-28 | Calculate rental duration    | The system must calculate rental duration based on the difference between start and end date and time. |
| FR-29 | Query active rental          | The system must allow querying whether a user has an active rental and return the associated information. |
| FR-30 | Publish return event         | The system must publish a `bicicleta_devuelta` event to RabbitMQ upon finalizing a rental, so the Bicycle Management service updates the bicycle status to available. |

---

## 1.5 Geolocation Service

| FR ID  | Title                          | Description |
|--------|--------------------------------|-------------|
| FR-31 | Register bike location              | The system must consume location events from RabbitMQ and register or update the geographical position of a bike using GPS coordinates (latitude, longitude), timestamp, and bike ID. |
| FR-32 | Get current bike location           | The system must allow retrieving the latest known location of a specific bike using its identifier. |
| FR-33 | Get active bikes locations          | The system must allow retrieving the locations of all active bikes with recent location updates. |
| FR-34 | Register bike from event            | The system must consume bike creation events from RabbitMQ and create a corresponding bike entry in the geolocation database. |
| FR-35 | Remove bike from event              | The system must consume bike deletion events from RabbitMQ and remove the corresponding bike entry from the geolocation database. |
| FR-36 | Validate bike before location update| The system must only process location events for bikes that exist in the geolocation database. |
| FR-37 | Asynchronous event processing       | The system must process incoming events asynchronously and ensure eventual consistency between services. |

# 2. Non-Functional Requirements

| ID | Title | Description |
|----|-------|-------------|
| NFR-01 | Security and authentication | All endpoints must require a valid JWT token. Passwords must be stored using a secure hashing algorithm with a unique salt per user. All communications must use HTTPS. |
| NFR-02 | Input validation and sanitization | All services must validate and sanitize input data to prevent SQL injection and other common attacks. Invalid or incomplete requests must be rejected before reaching the business logic layer. |
| NFR-03 | Standard error handling | All services must return standard HTTP codes (200, 201, 400, 401, 403, 404, 500) with descriptive error messages in JSON format. No internal stack traces or system details may be exposed to the client. |
| NFR-04 | Performance and response time | All CRUD and listing operations must respond in 500ms or less under normal conditions. |
| NFR-05 | Availability | All microservices must maintain a reasonable availability level during academic demonstration and testing periods, with no single point of failure in the core services. |
| NFR-06 | Concurrent access | The system must support multiple concurrent users performing operations without data corruption or service degradation under normal testing load. |
| NFR-07 | Data persistence and integrity | All microservices must store data in persistent databases. Each service must prevent duplicate or conflicting records within its domain. |
| NFR-08 | Service independence and deployability | Each microservice must be independently deployable via Docker without affecting the availability or behavior of other services. |
| NFR-09 | Pagination | All listing endpoints must support pagination with a default page size of 10 records. |
| NFR-10 | Observability and test coverage | Each microservice must maintain a minimum automated test coverage of 60%. Security events such as login attempts and token validation failures must be logged during the application runtime. |
| NFR-11 | Containerization | Each microservice must be packaged as an independent Docker image based on a lightweight base image. Each service must include a Dockerfile. |
| NFR-12 | Container orchestration | The system must be deployable on Kubernetes (EKS). Each microservice must be defined as an independent Kubernetes Deployment with its own resource limits, liveness and readiness probes, and environment-based configuration. |
| NFR-13 | Asynchronous messaging reliability | All inter-service communication through RabbitMQ must use durable exchanges and persistent messages to survive broker restarts.

# 3. Quality of Service (QoS) Targets (Associated to Non-functional Requirements)

| ID | Title | QoS Attribute | Description |
|----|-------|---------------|-------------|
| QoS-01 | Security Enforcement (NFR-01) | Security | To fulfill NFR-01, all services must enforce JWT token validation on every request, apply bcrypt password hashing with a unique salt per user and use HTTPS. |
| QoS-02 | Input Protection (NFR-02) | Security / Reliability | To fulfill NFR-02, all input data must be validated and sanitized before reaching business logic. Any request with missing, invalid or potentially malicious data must be rejected with a 400 response before any database interaction occurs. |
| QoS-03 | Error Predictability (NFR-03) | Reliability | To fulfill NFR-03, all services must return consistent HTTP status codes and structured JSON error bodies. No service may expose internal stack traces, database errors or system details to the client. |
| QoS-04 | Response Time (NFR-04) | Performance | To fulfill NFR-04, all CRUD and listing operations must respond in 500ms or less under normal testing and demonstration conditions. |
| QoS-05 | Availability (NFR-05) | Availability | To fulfill NFR-05, all microservices must remain operational and accessible during academic demonstration and testing periods, with no single point of failure in the core services. |
| QoS-06 | Concurrent Access (NFR-06) | Reliability | To fulfill NFR-06, the system must handle multiple concurrent users performing operations during normal testing load without data corruption, race conditions or service degradation. |
| QoS-07 | Data Persistence and Integrity (NFR-07) | Reliability | To fulfill NFR-07, all microservices must store data in persistent databases. Each service must enforce uniqueness constraints to prevent duplicate or conflicting records within its own domain. |
| QoS-08 | Service Independence (NFR-08) | Maintainability | To fulfill NFR-08, each microservice must be independently deployable via Docker without affecting the availability or behavior of any other service. Restarting or redeploying one service must be transparent to the rest of the system. |
| QoS-09 | Pagination (NFR-09) | Usability | To fulfill NFR-09, all listing endpoints must return paginated responses with a default page size of 10 records, preventing large uncontrolled data responses. |
| QoS-10 | Observability and Test Coverage (NFR-10) | Maintainability | To fulfill NFR-10, each microservice must maintain a minimum automated test coverage of 60%. Login attempts and token validation failures must be logged during application runtime for basic observability. |
| QoS-11 | Containerization (NFR-11) | Deployability | To fulfill NFR-11, each microservice must be packaged as an independent Docker image using a lightweight base image. Each service must include a Dockerfile. |
| QoS-12 | Container Orchestration (NFR-12) | Deployability / Scalability | To fulfill NFR-12, the system must be deployable on Kubernetes. Each microservice must be defined as an independent Deployment with liveness and readiness probes, and environment configuration. |
| QoS-13 | Messaging Reliability (NFR-13) | Reliability | To fulfill NFR-13, all RabbitMQ exchanges must be declared as durable and all published messages must be persistent. |

# 4. Context Diagram Explanation

The following context diagram provides a high-level view of the Bicycle Network System and its interactions with external entities. It defines the system boundary and shows what data flows in and out, without exposing internal implementation details.

![CONTEXTO BIKES drawio (1)](https://github.com/user-attachments/assets/d9630fcb-1a0b-409b-b8d7-c92d84660fa1)

## 4.1. External Entities
### 4.1.1. **Admin User**

Admin User is responsible for managing the bicycle registry and monitoring the overall fleet status within the platform.

**Inbound (to System):**

* Login request
* Create, edit or delete bicycle
* Manage rental records

**Outbound (from System):**

* Authentication token (JWT)
* Bicycle list and status
* Rental history and reports

### 4.1.2. **Auth User**

Auth User is the end user of the platform. They interact with the system to rent bicycles, consult available events and routes, and manage their rental activity.

**Inbound (to System):**

* Sign-up / Login request
* Browse events and routes
* Request bicycle rental
* Return bicycle

**Outbound (from System):**

* Authentication token (JWT)
* Event and route list
* Rental confirmation
* Availability status

### 4.1.3. **External Maps**

External Maps Service is the external geolocation provider consumed by the system to support the interactive map module powered by Leaflet.js.

**Inbound (to System):**

* Map tiles

**Outbound (from System):** 

* Tile requests (coordinates and zoom level)

# 5. Sequence Diagram

## 5.1 Bicycles

<img width="904" height="1596" alt="SEQ BICYCLE" src="https://github.com/user-attachments/assets/458ba69a-1646-4c83-b6c8-71f8557d2386" />

## 5.2 Events

![hP1FQyCm3CNl_XIYzz9x8QCBoSfWWsxzSzTi3GofdSbsIndxxajKTtIqos7q54VwyPxUcuM87DEsKQYZPrW7OjLs8wjjYox2w7xn27ECjCV3232Sth-XUaVTvzbgze5uPpK9A-FbSQ0CHdp3G2UwAeMfIgMA0ZQMzaS-G56e_WuOtvtSfZ2lLp0XsQiyxFVd3bDuyBn7Di3qaIX4TRxjwQgSmaiYFa1MgaeONwZ87pJsGk3y](https://github.com/user-attachments/assets/96b68c74-2f06-456c-8f08-5ecf67a2f9c8)

## 5.3 Auth Service

### 5.3.1 User registration
 
> Covers: FR-17

![Auth - Registro de usuario](https://github.com/user-attachments/assets/be6426b1-8823-4654-99e5-fa65160f61d7)

**Flow description:**
The client sends the registration request. The Auth Service validates the email format and checks for duplicates in PostgreSQL. If the email is new, it hashes the password with bcrypt and inserts the user. Upon success, it publishes a `user.registered` event to RabbitMQ asynchronously and returns `201` with the created user data.
 
---
 
### 5.3.2 Login with email and password
 
> Covers: FR-18, FR-20, FR-21

![Auth — Login con Google OAuth](https://github.com/user-attachments/assets/c8d4bb91-fe1a-460b-8a0a-a3df9fe82e3d)

**Flow description:**
The client visits `/auth/google/login` and is redirected to Google's consent screen. After the user approves, Google sends an authorization code to the callback endpoint. The Auth Service exchanges it for user info, checks whether the email exists in PostgreSQL (creating the account if not), generates tokens, and returns `200`.
 
---
 
## 5.4 Rental Service
 
### 5.4.1 Create rental
 
> Covers: FR-23, FR-26, FR-27

![Alquiler — Crear alquiler](https://github.com/user-attachments/assets/f8158f18-f5f2-4d32-a724-98cd8bd756e5)

**Flow description:**
The client sends a rental request with the bicycle ID. The Rental Service validates the JWT, checks that the user has no active rental `[alt: 409]`, then publishes a availability check message to RabbitMQ. The Bicycle Service consumes the message and responds with the bicycle's availability status. If unavailable `[alt: 409]`, the request is rejected. Otherwise, the rental is created with status `active` and `201` is returned.
 
---
 
### 5.4.2 Finalize rental
 
> Covers: FR-24, FR-25, FR-28, FR-30

![Alquiler — Finalizar alquiler](https://github.com/user-attachments/assets/b97e31d0-26c3-493c-a1e6-c94c7abee871)

**Flow description:**
The client sends a finalize request. The Rental Service validates the JWT and checks that the rental exists and is active `[alt: 404/409]`. It records the end time, calculates the duration, and publishes a `bicycle_returned` event to RabbitMQ. The Bicycle Service consumes the event asynchronously and updates the bicycle status to available. The Rental Service returns `200` with the end time and duration.
 
---
 
### 5.4.3 Query active rental
 
> Covers: FR-29

![alquiler_consultar](https://github.com/user-attachments/assets/a5ecce72-32af-43f3-94c3-2bdbaf96aa1d)

**Flow description:**
The client sends a query request. The Rental Service validates the JWT and extracts the user ID. It queries PostgreSQL for an active rental associated with that user. If none exists `[alt: 404]`, it returns a not found response. Otherwise, it calculates the partial duration and returns `200` with the rental details.

---
 
## 5.5 Geolocation Service

> Covers: FR-31, FR-32, FR-33, FR-34, FR-35, FR-36, FR-37

<img width="1340" height="645" alt="image" src="https://github.com/user-attachments/assets/6249d45c-5260-4aca-8981-9fd81791bd6a" />

# 6. Architecture Decision Records

---
## 6.0 Why Microservices?
 
## Introduction: Decomposition into 5 Microservices
 
The Bicycle Network System is decomposed into five independent microservices — Auth, Bicycles, Events, Rental, and Geolocation — following the principles of Domain-Driven Design (DDD) and the Single Responsibility Principle.
 
Each microservice owns a well-defined bounded context, its own database, and communicates with others either through REST APIs or asynchronous messaging via RabbitMQ. This decomposition was driven by the following reasons:
 
**Independent scalability:** Each domain has different load profiles. The Auth service handles bursts during peak login times, the Rental service handles concurrent rental operations, and the Geolocation service processes a continuous stream of IoT location updates. A monolithic architecture would require scaling the entire system to address the bottleneck of a single domain.
 
**Fault isolation:** A failure in the Events service does not affect the ability of users to rent bicycles. A failure in the Geolocation service does not prevent authentication. Each service can fail, restart, or be redeployed independently without cascading failures.
 
**Technology flexibility:** Different domains have different technical requirements. The Geolocation service benefits from async-first processing and geospatial indexing with MongoDB, while the Rental service benefits from Go's native concurrency for handling simultaneous rental operations. A monolith would force a single technology stack across all domains.
 
**Team autonomy:** Each microservice can be owned, developed, and deployed by an independent team member without coordination overhead, reducing merge conflicts and enabling parallel development.
 
**Clear domain boundaries:** The five domains — authentication, bicycle management, event management, rental lifecycle, and geolocation — are naturally independent with minimal overlap. This makes each service easy to understand, test, and evolve without affecting others.

## 6.1. Microservices technologies ADR's

### 6.1.1. Bicycle Microservice

#### ADR-01: Python + FastAPI as language and framework

##### Architectural Decision

It is decided to implement the Bicycle CRUD microservice using Python as the programming language and FastAPI as the framework for building the REST API, covering endpoint exposure, request validation, JWT authentication, and RabbitMQ event publishing.

---

##### Impacts and Implications

FastAPI provides native request validation through Pydantic models, automatic type coercion, and clear error messages with no additional dependencies. Its async-first design handles I/O-bound workloads efficiently, achieving response times well. Both Python and FastAPI are open source with no commercial licensing cost.

---

##### Problem & Constraints

###### Problem

The microservice must handle 4 CRUD operations, JWT authentication, type filtering, pagination, and RabbitMQ event publishing — simple enough for a small team without sacrificing structure or code quality.

###### Context

Low-complexity service within the Bicycle Network System. Volatility is low; tolerance to failure is medium, as Rental and Geolocation depend on its published events.

###### Scope

Applies exclusively to the Bicycle CRUD microservice. Other microservices may adopt different technologies based on their own domain needs.

###### Constraints

- Must integrate with RabbitMQ fanout exchange `bike.events`.
- Must be deployable as an independent Docker container.
- All endpoints must require JWT authentication.

###### Assumptions

- All operations are I/O bound — no CPU-intensive processing required.
- Team has Python experience.
- Bicycle data model is stable and well-defined.

---

##### Solution Analysis

###### Solution Architecture

Request validation is handled natively by Pydantic models — each endpoint declares its input and output schemas as typed Python classes, and FastAPI enforces them automatically before the handler executes.

JWT authentication is implemented as a FastAPI dependency (`Depends`) using the `python-jose` library, injected into every protected route and rejecting requests with 401 or 403 before reaching any business logic.

RabbitMQ publishing is isolated in a `messaging/rabbitmq.py` module using a Python library, publishing persistent messages (`delivery_mode: PERSISTENT`) after successful database commits on creation and deletion operations.

PostgreSQL is accessed via the `asyncpg` library with connection pooling, keeping the data access layer lightweight and fully asynchronous. The service is packaged as a Docker image.

###### Rationale

Python with FastAPI was selected because it offers the best balance between simplicity, validation robustness and development speed for a microservice of this complexity level. Pydantic's type-based validation is more expressive and readable than JSON Schema definitions, reducing the risk of validation gaps on fields like `type`.

Django and Flask were discarded — Django introduces unnecessary ORM and admin overhead for a service with 4 simple query patterns, and Flask requires assembling validation, async support and schema enforcement from separate libraries, increasing setup complexity.

Node.js with Fastify was discarded in favor of Python to align with the team's stronger familiarity with Python, reducing onboarding time and the risk of implementation errors within the project timeline.

---

#### ADR-02: PostgreSQL as the database

##### Architectural Decision

It is decided to use PostgreSQL as the persistent storage system for the Bicycle CRUD microservice, containing the `bikes` table with all registered bicycle records.

---

##### Impacts and Implications

PostgreSQL's ACID properties guarantee that database transactions commit before RabbitMQ events are published, preventing inconsistent state across services. Its relational model fits the fixed schema (id, brand, type, color) cleanly, with native UUID support and efficient indexed queries for type filtering. Open source with no commercial licensing cost.

---

##### Problem & Constraints

###### Problem

The microservice needs persistent, reliable storage with atomic writes, efficient filtered queries, and UUID primary keys, deployable within a containerized architecture.

###### Context

Structured, stable dataset with low query complexity. Primary patterns: insert one, select all with filters and pagination, select one by id, update one by id, delete one by id.

###### Scope

Applies exclusively to the Bicycle microservice database, following the Database per Service principle.

###### Constraints

- Must support UUID as native primary key type.
- Must guarantee transactional consistency for write operations.
- Must support efficient filtering by `type` column.
- Must be deployable as a Docker container.

###### Assumptions

- Moderate data volume — no horizontal scaling needed short term.
- Schema is stable and does not require flexible or dynamic fields.

---

##### Solution Analysis

###### Solution Architecture

PostgreSQL is deployed as an AWS DB instance. definng the `bikes` table.


###### Rationale

PostgreSQL's relational model and CHECK constraints provide data integrity beyond application-level validation. Its transaction guarantees are critical for the event publishing flow — a deletion must fully commit before `bike.deleted` is published. `pg` was preferred over TypeORM or Prisma since 4 simple query patterns do not justify ORM abstraction overhead.

---

### 6.1.2. Events Microservice

## ADR-01: Python + FastAPI as the language and framework of the microservice

### Architectural Decision
It is decided to implement the Events microservice using Python as the programming language and FastAPI as the framework for building the REST API. This decision applies to the service layer of the microservice, including endpoint exposure for event management (routes, competitions), data validation, and business logic.

### Impacts and Implications
The adoption of Python with FastAPI enables agile, clear, and highly maintainable development. FastAPI simplifies the creation of REST APIs with a clean structure and provides built-in data validation using strong typing with Pydantic, reducing runtime errors.

Additionally, it provides automatic documentation generation (OpenAPI/Swagger), which facilitates testing, API consumption, and system maintenance.

By using FastAPI across all microservices, technological heterogeneity is eliminated, reducing operational complexity and improving team productivity.

Asynchronous programming is not used, since the microservice does not require intensive concurrency handling.

No commercial licenses are required, as Python and FastAPI are open source.

---

### Problem & Constraints

#### Problem
The microservice must manage the lifecycle of cycling events, including creation, retrieval, update, and deletion, ensuring simplicity, consistency, and maintainability.

#### Context
The Events microservice manages information about routes, competitions, and general events. It does not require communication with other microservices or intensive concurrent processing.

#### Scope
This decision applies only to the Events microservice, while maintaining technological consistency with other system components.

#### Constraints
- Deployment in Docker containers within EKS (Kubernetes)  
- Low response time for CRUD operations  
- Simplicity in implementation and maintenance  
- No asynchronous communication or messaging  

#### Assumptions
- Traffic will be low to moderate  
- Operations are simple (CRUD)  
- High concurrency is not required  
- The team has knowledge of Python  

---

### Solution Analysis

#### Solution Architecture
The microservice exposes a REST API built with FastAPI, structured in layers (routers → services → repositories).

Endpoints are implemented synchronously, prioritizing simplicity and clarity. The service is packaged in a Docker image based on `python:3.11-slim` and deployed in Kubernetes (EKS).

#### Rationale
FastAPI was selected for its ease of use, code clarity, and built-in support for validation and automatic documentation.

Since the microservice does not require high concurrency or communication with other services, asynchronous features are not necessary, allowing for a simpler and more maintainable implementation.

Standardizing the stack with FastAPI reduces the learning curve and improves team productivity.

---

## ADR-02: Use of PostgreSQL as a relational database for event persistence

### Architectural Decision
It is decided to use PostgreSQL as the relational database management system for the persistence of the Events microservice. This includes storing structured information such as routes, competitions, dates, and locations.

### Impacts and Implications
Using PostgreSQL ensures data integrity and consistency through constraints, primary keys, and ACID transactions.

This is especially important for event management, where data must remain structured and consistent. PostgreSQL also provides good performance for queries and supports scaling for moderate workloads.

Using a relational database requires defining a structured schema, which demands initial planning but improves maintainability and clarity.

PostgreSQL is open source and does not require licensing costs.

---

### Problem & Constraints

#### Problem
The microservice must store and query structured event data efficiently and consistently.

#### Context
Events have well-defined attributes such as name, type, date, location, and description. Flexibility is not a priority; consistency is.

#### Scope
This decision applies only to the Events microservice.

#### Constraints
- Integration via ORM or direct queries  
- Deployment in Amazon RDS  
- Low response time for queries  
- Support for moderate data growth  

#### Assumptions
- Data is structured  
- Schema changes are infrequent  
- Consistency is prioritized over flexibility  
- Data volume will be manageable  

---

### Solution Analysis

#### Solution Architecture
The microservice uses PostgreSQL as the main database. Data access is implemented through a repository layer using an ORM such as SQLAlchemy.

Schema migrations are used to manage changes, and indexes are applied to optimize queries.

#### Rationale
PostgreSQL was selected for its robustness, ACID compliance, and ability to efficiently manage structured data.

Compared to NoSQL databases, it ensures data integrity without added complexity, making it ideal for a CRUD-based microservice.

Its simplicity, performance, and maturity make it a strong choice.

### 6.1.3. Auth Microservice

### ADR-01: Python + FastAPI as language and framework
 
#### Architectural Decision
 
It is decided to implement the Auth microservice using Python as the programming language and FastAPI as the framework for building the REST API, covering user registration, login, password recovery, JWT token management, account lockout, and Google OAuth 2.0 authentication.
 
---
 
#### Impacts and Implications
 
FastAPI provides native request validation through Pydantic models, automatic type coercion, and clear error messages with no additional dependencies. Its async-first design handles I/O-bound workloads efficiently. Automatic OpenAPI documentation is generated out of the box, facilitating testing and integration with other services. Both Python and FastAPI are open source with no commercial licensing cost.
 
---
 
#### Problem & Constraints
 
##### Problem
 
The microservice must handle user registration, authentication, JWT token issuance and revocation, password recovery, account lockout after failed attempts, and Google OAuth 2.0 integration — a well-defined and stable set of operations suitable for a small team without sacrificing structure or security.
 
##### Context
 
Security-critical service within the Bicycle Network System. It is the entry point for all users and the most sensitive service in the system. Volatility is low; tolerance to failure is low, as no other service is accessible without a valid JWT.
 
##### Scope
 
Applies exclusively to the Auth microservice. Other microservices may adopt different technologies based on their own domain needs.
 
##### Constraints
 
- Must issue and validate JWT Access Tokens (15–60 min) and Refresh Tokens (7 days).
- Must integrate with Google OAuth 2.0 via Authlib.
- Must be deployable as an independent Docker container.
- All protected endpoints must require JWT authentication.
- Passwords must be stored using bcrypt with a unique salt per user.
 
##### Assumptions
 
- All operations are I/O bound — no CPU-intensive processing required.
- Team has Python experience.
- User data model is stable and well-defined.
 
---
 
#### Solution Analysis
 
##### Solution Architecture
 
Request validation is handled natively by Pydantic models — each endpoint declares its input and output schemas as typed Python classes, and FastAPI enforces them automatically before the handler executes.
 
JWT authentication is implemented using the `python-jose` library for token generation and validation, and `passlib[bcrypt]` for secure password hashing. Each protected route uses a FastAPI dependency (`Depends`) that validates the token and rejects requests with `401` before reaching business logic.
 
Google OAuth 2.0 is handled via `Authlib`, which manages the authorization code flow, token exchange, and user info retrieval from Google's OpenID Connect endpoint.
 
Account lockout is enforced at the service layer — failed attempts are counted per user in PostgreSQL, and accounts are locked for 15 minutes after 5 consecutive failures.
 
PostgreSQL is accessed via SQLAlchemy with connection pooling. The service is packaged as a Docker image based on `python:3.11-slim`.
 
##### Rationale
 
Python with FastAPI was selected because it offers the best balance between simplicity, validation robustness, and development speed for a security-critical service of this complexity level. The team's existing Python experience reduces implementation risk within the project timeline.
 
Django was discarded — it introduces unnecessary ORM, admin, and middleware overhead for a service focused exclusively on authentication. Flask was discarded because it requires assembling validation, async support, and schema enforcement from separate libraries, increasing setup complexity and the risk of security gaps.
 
Node.js with Express was discarded in favor of Python to leverage the team's stronger familiarity, reducing onboarding time and the risk of implementation errors in a security-sensitive context.
 
---
 
### ADR-02: PostgreSQL as the database
 
#### Architectural Decision
 
It is decided to use PostgreSQL as the persistent storage system for the Auth microservice, containing the `users` and `refresh_tokens` tables.
 
---
 
#### Impacts and Implications
 
PostgreSQL's ACID properties guarantee transactional consistency for critical operations such as user creation, token issuance, and account lockout updates. Its relational model fits the stable schema cleanly, with native UUID support and efficient indexed queries. Open source with no commercial licensing cost.
 
---
 
#### Problem & Constraints
 
##### Problem
 
The microservice needs persistent, reliable storage with atomic writes, efficient queries, and UUID primary keys, deployable within a containerized architecture.
 
##### Context
 
Structured, stable dataset with well-defined relationships between users and refresh tokens. Primary patterns: insert user, select user by email, update failed attempts and lockout status, insert and revoke refresh tokens.
 
##### Scope
 
Applies exclusively to the Auth microservice database, following the Database per Service principle.
 
##### Constraints
 
- Must support UUID as native primary key type.
- Must guarantee transactional consistency for write operations.
- Must support efficient lookup by email and token fields.
- Must be deployable as a Docker container.
 
##### Assumptions
 
- Moderate data volume — no horizontal scaling needed short term.
- Schema is stable and does not require flexible or dynamic fields.
- Consistency and integrity are prioritized over flexibility.
 
---
 
#### Solution Analysis
 
##### Solution Architecture
 
PostgreSQL is deployed as an independent container. The schema defines two tables: `users` (id, email, hashed_password, is_active, is_locked, failed_attempts, locked_until, reset_token, reset_token_expires) and `refresh_tokens` (id, user_id, token, is_revoked, expires_at). SQLAlchemy manages connection pooling and schema creation on startup via `Base.metadata.create_all`.
 
##### Rationale
 
PostgreSQL's relational model and transaction guarantees are critical for the Auth service — account lockout updates and token revocations must be atomic. MongoDB was discarded because the Auth data model is relational and benefits from schema enforcement and foreign key constraints. Redis was considered for token storage but discarded because it does not provide the durability guarantees required for persistent refresh token management.
 
---
 
### 6.1.4 Rental Microservice
 
### ADR-01: Go + Gin as language and framework
 
#### Architectural Decision
 
It is decided to implement the Rental microservice using Go as the programming language and Gin as the HTTP framework for building the REST API, covering rental creation, finalization, status management, and active rental queries.
 
---
 
#### Impacts and Implications
 
Go's compiled nature and lightweight goroutine model provide significantly better throughput and lower memory usage compared to interpreted languages, which is relevant for a service that handles concurrent rental operations in real time. Gin adds minimal overhead over Go's standard `net/http` library while providing routing, middleware, and request binding. Go produces a single self-contained binary, resulting in a smaller and faster Docker image. Both Go and Gin are open source with no commercial licensing cost.
 
---
 
#### Problem & Constraints
 
##### Problem
 
The microservice must handle concurrent rental creation requests, validate bicycle availability via RabbitMQ, enforce business rules (no duplicate active rentals), calculate rental durations, and publish return events asynchronously — all while maintaining low response times under simultaneous user load.
 
##### Context
 
The Rental service is the most concurrency-sensitive service in the system. Multiple users may attempt to rent different bicycles simultaneously, and each request involves JWT validation, internal state checks, asynchronous RabbitMQ communication, and a database write. This makes performance and concurrency handling a primary design concern.
 
##### Scope
 
Applies exclusively to the Rental microservice. The decision to use Go here does not affect the technology choices of other microservices.
 
##### Constraints
 
- Must integrate with RabbitMQ for bicycle availability checks and return event publishing.
- Must validate JWT tokens issued by the Auth microservice.
- Must be deployable as an independent Docker container.
- Must handle concurrent rental requests without data corruption or race conditions.
 
##### Assumptions
 
- Workload is I/O bound but concurrency-sensitive.
- Team member has prior experience with Go.
- Rental data model is stable and well-defined.
 
---
 
#### Solution Analysis
 
##### Solution Architecture
 
The service is structured in layers: routers → handlers → services → repositories → messaging.
 
REST endpoints are exposed via Gin, with JWT validation implemented as a Gin middleware using `golang-jwt/jwt`. Each request passes through the middleware before reaching the handler, rejecting unauthorized requests with `401` before any business logic executes.
 
Database access is handled via GORM with PostgreSQL, using connection pooling for efficient concurrent access. Transactions are used for rental creation to ensure atomicity between the database write and the RabbitMQ publish.
 
RabbitMQ communication is handled via `amqp091-go`. Availability checks follow a request-reply pattern: the service publishes a `check_availability` message and waits for a response from the Bicycle service via a dedicated reply queue. Return events (`bicycle_returned`) are published asynchronously after the rental is finalized.
 
The service is packaged as a Docker image using a multi-stage build — the first stage compiles the binary and the second stage copies it into a minimal `alpine` base image, resulting in a small final image.
 
##### Rationale
 
Go was selected over Python (FastAPI) for this specific service because of its superior concurrency model and performance characteristics under simultaneous load — goroutines are significantly more lightweight than Python threads or async tasks, making Go a better fit for handling concurrent rental requests efficiently.
 
Python with FastAPI was considered but discarded for this service specifically because its async model, while capable, introduces more overhead and complexity when handling concurrent stateful operations like rental creation with RabbitMQ round-trips.
 
Java with Spring Boot was discarded due to higher memory usage, longer startup time, and greater operational complexity compared to Go's single binary deployment.
 
Node.js with Express was discarded because Go provides stronger type safety and better performance for concurrent workloads without sacrificing code clarity.
 
Gin was selected over other Go frameworks (Echo, Fiber) due to the team member's prior experience with it, reducing implementation risk within the project timeline.
 
---
 
### ADR-02: PostgreSQL as the database
 
#### Architectural Decision
 
It is decided to use PostgreSQL as the persistent storage system for the Rental microservice, containing the `rentals` table with all rental records.
 
---
 
#### Impacts and Implications
 
PostgreSQL's ACID properties guarantee atomicity for rental creation — a rental must be fully committed before the availability confirmation is considered final. Its relational model fits the rental schema cleanly, with native UUID support, timestamp types for duration calculation, and efficient indexed queries by user ID and status. Open source with no commercial licensing cost.
 
---
 
#### Problem & Constraints
 
##### Problem
 
The microservice needs persistent, reliable storage with atomic writes, efficient queries by user and status, and strong consistency guarantees for concurrent rental operations.
 
##### Context
 
Structured, stable dataset with clear relationships. Primary patterns: insert rental, select active rental by user ID, update rental status and end time, calculate duration from timestamps.
 
##### Scope
 
Applies exclusively to the Rental microservice database, following the Database per Service principle.
 
##### Constraints
 
- Must support UUID as native primary key type.
- Must guarantee transactional consistency for concurrent rental writes.
- Must support efficient queries by user_id and status fields.
- Must be deployable as a Docker container.
 
##### Assumptions
 
- Moderate data volume — no horizontal scaling needed short term.
- Schema is stable and well-defined.
- Consistency is prioritized over flexibility.
 
---
 
#### Solution Analysis
 
##### Solution Architecture
 
PostgreSQL is deployed as an independent container. The schema defines the `rentals` table: id (UUID), user_id (UUID), bicycle_id (UUID), status (active / finalized / cancelled), start_time (timestamp), end_time (timestamp nullable), duration (interval nullable). GORM manages connection pooling and schema migrations via `AutoMigrate`. Indexes are created on `user_id` and `status` for efficient active rental lookups.
 
##### Rationale
 
PostgreSQL's transaction guarantees are critical for the Rental service — concurrent rental creation requests must be handled atomically to prevent two users from renting the same bicycle simultaneously. MongoDB was discarded because the rental data model is relational and requires strong consistency. Redis was discarded as it does not provide the durability required for persistent rental records.

---

### 6.1.5. Geolocation Microservice

#### ADR-01: Python + FastAPI as language and framework

##### Architectural Decision

It is decided to implement the Geolocation microservice using Python as the programming language and FastAPI as the framework to handle REST endpoints and asynchronous event consumption from RabbitMQ.

---

##### Impacts and Implications

FastAPI provides native support for asynchronous processing using `async/await`, which is critical for consuming RabbitMQ events efficiently without blocking the service (FR-31, FR-37). It also includes automatic request validation via Pydantic and OpenAPI documentation generation.

Python enables rapid development and clean integration with geospatial libraries if needed in the future. The asynchronous model allows handling high-frequency IoT location updates with low latency.

---

##### Problem & Constraints

###### Problem

The microservice must process a continuous stream of location events, synchronize bike lifecycle events, and expose query endpoints for retrieving geolocation data.

###### Context

This service operates in an event-driven architecture where it depends on events from the Bicycle service and GPS devices. It must ensure eventual consistency and high availability.

###### Scope

Applies exclusively to the Geolocation microservice.

###### Constraints

- Must consume events from RabbitMQ queues (`bike.events`, `location.events`).
- Must expose REST endpoints for querying location data.
- Must handle asynchronous processing efficiently.
- Must be deployable as an independent Docker container.
- Response time ≤ 200ms for read operations (NFR).

###### Assumptions

- Workload is I/O bound (network + DB).
- High frequency of location updates from IoT devices.
- Team has experience with Python.

---

##### Solution Analysis

###### Solution Architecture

The service is structured in layers: routers → services → repositories → messaging.

- REST endpoints are exposed via FastAPI.
- Event consumption is handled using `aio-pika` with async workers.
- Data validation is handled via Pydantic models.
- The service runs on an ASGI server (Uvicorn).

###### Rationale

FastAPI was chosen over Flask due to its native async support and performance. Node.js was discarded to leverage Python’s ecosystem and better handling of async consumers in this context. Spring Boot was discarded due to higher complexity and resource usage.

---

#### ADR-02: MongoDB with geospatial indexes as database

##### Architectural Decision

It is decided to use MongoDB as the persistence layer for the Geolocation microservice, leveraging geospatial indexes to efficiently store and query bike locations.

---

##### Impacts and Implications

MongoDB allows flexible document storage for bike location data and supports geospatial queries (e.g., proximity searches, bounding boxes). This aligns with FR-31, FR-32, and FR-33.

Geospatial indexing enables efficient queries for active bikes and future features like “find nearby bikes”.

---

##### Problem & Constraints

###### Problem

The system must store and retrieve geolocation data efficiently, supporting frequent updates and spatial queries.

###### Context

Location data is dynamic, frequently updated, and does not require strict relational constraints.

###### Scope

Applies only to the Geolocation microservice.

###### Constraints

- Must support geospatial indexing.
- Must allow high write throughput.
- Must support flexible schema evolution.
- Must be deployable in a containerized environment.

###### Assumptions

- Location updates are frequent (write-heavy workload).
- Queries are simple (latest location per bike).
- No need for joins or relational constraints.

---

##### Solution Analysis

###### Solution Architecture

- Each bike is stored as a document with:
  - `bike_id`
  - `location` (GeoJSON: Point)
  - `timestamp`
- A **2dsphere index** is created on the location field.
- Access is handled via an async MongoDB driver (Motor).

###### Rationale

MongoDB was chosen over PostgreSQL because of its native geospatial support and better performance for high-frequency updates. Redis was discarded as it is not ideal for persistent storage. PostgreSQL + PostGIS was considered but rejected due to higher complexity for this use case.

---

#### ADR-03: RabbitMQ as event broker

##### Architectural Decision

It is decided to use RabbitMQ as the message broker to handle asynchronous communication between microservices and IoT devices.

---

##### Impacts and Implications

RabbitMQ enables decoupling between services and ensures reliable message delivery. It supports pub/sub patterns required for bike lifecycle events and location updates (FR-34, FR-35, FR-31).

Persistent messages ensure durability in case of broker restarts.

---

##### Problem & Constraints

###### Problem

The system must process asynchronous events from multiple producers (Bike service and GPS devices) reliably and at scale.

###### Context

The architecture follows an event-driven model with multiple consumers and producers.

###### Scope

Applies to inter-service communication and IoT ingestion.

###### Constraints

- Must support fanout exchange (`bike.events`).
- Must support durable queues (`bikes.geo`, `location.geo`).
- Messages must be persistent.
- Must guarantee at-least-once delivery.

###### Assumptions

- Duplicate messages may occur → system must be idempotent.
- Eventual consistency is acceptable.

---

##### Solution Analysis

###### Solution Architecture

- Exchange: `bike.events` (fanout)
- Exchange: `location.events`
- Queues:
  - `bikes.geo`
  - `location.geo`
- Consumer implemented using `aio-pika`
- Messages marked with `delivery_mode: 2`

###### Rationale

RabbitMQ was chosen over Kafka due to lower operational complexity and better fit for moderate throughput systems. It provides sufficient reliability and flexibility for this use case.

---

## 6.2. Infrastructure & DevOps ADR's

### 6.2.1. RabbitMQ

#### ADR-01: RabbitMQ as message broker for asynchronous communication

##### Architectural Decision

It is decided to use RabbitMQ as the message broker for asynchronous inter-service communication, specifically for publishing `bike.created` and `bike.deleted` events to a fanout exchange named `bike.events` after successful bicycle creation and deletion operations.

---

##### Impacts and Implications

RabbitMQ fully decouples the Bicycle microservice from its consumers — it publishes to the exchange without knowing which services are subscribed. Adding a new consumer only requires binding a new queue, with no changes to the Bicycle microservice (NFR-08). Message persistence (`delivery_mode: 2`) ensures events survive broker restarts. Open source with no commercial licensing cost.

---

##### Problem & Constraints

###### Problem

Rental and Geolocation must update their own databases when a bicycle is created or deleted. Synchronous HTTP calls would create tight coupling — if a consumer is down, the bicycle operation fails. An asynchronous solution is required to ensure eventual consistency without availability dependencies.

###### Context

The Bicycle microservice publishes `bike.created` and `bike.deleted` events carrying the `bicycle_id`. Each consumer maintains its own database and processes events independently through dedicated queues (`bikes.rental`, `bikes.geo`).

###### Scope

Applies to the event publishing responsibility of the Bicycle microservice. Event consumption is documented in the Rental and Geolocation ADRs.

###### Constraints

- No synchronous HTTP calls between microservices for state change notifications.
- Events must be published only after the DB transaction commits.
- Messages must be durable and survive broker restarts.
- Must be deployable as a Docker container.

###### Assumptions

- The `bike.events` exchange is declared as durable on service startup.
- Each consumer declares and binds its own queue independently.
- Eventual consistency is acceptable for this use case.
- If RabbitMQ is unavailable, the bicycle operation completes and the failure is logged for recovery.

---

##### Solution Analysis

###### Solution Architecture

On startup, the Bicycle microservice declares a durable fanout exchange `bike.events` via `amqplib`. On every successful create or delete, it publishes a persistent JSON message:

Each consumer independently declares its own durable queue and binds it to the exchange. The publishing logic is isolated in `messaging/rabbitmq.js` with a single persistent connection reused across all publish operations.

###### Rationale

**vs. direct HTTP calls:** Creates tight coupling and availability dependencies — rejected.

**vs. Kafka:** Designed for high-throughput streaming at scale. Introduces unnecessary operational complexity (broker clusters, partitioning, consumer groups) for the moderate event volume of this system — rejected.

**vs. Redis Pub/Sub:** Does not persist messages — a consumer offline when a message is published loses it permanently. RabbitMQ's durable queues guarantee delivery even after consumer outages — Redis rejected.

Fanout exchange is preferred over topic because all consumers receive all events and no routing logic is needed. If selective consumption is required in the future, the exchange type can be changed without modifying the publisher.

---

### 6.2.2 Frontend

---

#### ADR-01: Use of React for frontend development

#### Architectural Decision
It is decided to use React as the main library for frontend development. This applies to UI construction, API consumption, and component organization.

#### Impacts and Implications
React enables the development of modern, dynamic, and reusable interfaces through a component-based approach, improving maintainability and scalability.

It has a large ecosystem and community, allowing easy integration with libraries for state management, routing, and API consumption. Its Virtual DOM improves rendering performance.

JavaScript usage ensures alignment with widely adopted web technologies.

React is open source and does not require licensing costs.

---

#### Problem & Constraints

##### Problem
An interactive UI is required to manage bicycles, cycling events, maps, and reservations efficiently.

##### Context
The frontend is the main interaction point for users. It must be responsive and capable of consuming backend APIs via API Gateway.

##### Scope
Applies only to the frontend.

##### Constraints
- Integration with FastAPI REST APIs  
- Low loading time  
- Maintainability and scalability  
- Browser compatibility  

#### Assumptions
- The team knows JavaScript  
- The app is dynamic  
- Components are reusable  
- No SSR required  

---

#### Solution Analysis

##### Solution Architecture
The frontend is developed as a SPA using React, structured in reusable components with separation of concerns.

API consumption is done via fetch or Axios. State is managed using hooks or additional libraries if needed.

##### Rationale
React was chosen for its flexibility, ease of use, and scalability.

Its ecosystem and popularity ensure long-term support and integration capabilities.

It fits perfectly with microservices architectures consuming APIs via API Gateway.

---

#### ADR-02: Frontend deployment on Amazon S3 as static hosting

##### Architectural Decision
It is decided to deploy the frontend as a static website on Amazon S3 instead of using a traditional server-based deployment.

#### Impacts and Implications
Amazon S3 allows hosting static assets (HTML, CSS, JS) with high availability, scalability, and low cost.

This removes the need to manage frontend servers, reducing operational complexity.

However, it does not support server-side rendering (SSR), which is not required.

---

#### Problem & Constraints

##### Problem
A scalable, efficient, and low-cost deployment strategy is required.

##### Context
The frontend is a SPA consuming APIs via API Gateway and does not require backend processing.

##### Scope
Applies only to frontend deployment.

##### Constraints
- Integration with backend via HTTP and API Gateway  
- High availability  
- Low operational cost  
- Easy CI/CD  

##### Assumptions
- Fully static frontend  
- No SSR needed  
- Traffic may grow  
- Cost optimization is important  

---

#### Solution Analysis

##### Solution Architecture
The frontend is built into static files and deployed in an S3 bucket configured for static hosting.

##### Rationale
Amazon S3 was selected for its simplicity, availability, and low cost.

It removes infrastructure management and fits perfectly with SPA architectures like React.

It enables independent scaling and deployment of frontend and backend.


### 6.2.3 AWS

---

#### ADR-01: AWS as cloud provider

##### Architectural Decision

It is decided to use Amazon Web Services (AWS) as the cloud provider for deploying the Bicycle Network System, including all microservices, messaging infrastructure, and databases.

---

##### Impacts and Implications

AWS provides a wide range of managed services that align with the system's needs, including containerized deployments and scalable databases. This reduces operational overhead and accelerates development.

The platform supports horizontal scalability, high availability, and fault tolerance, which are critical for handling asynchronous event processing.

Using AWS also enables seamless integration between services (compute, messaging, storage, networking), improving system reliability and maintainability.

---

##### Problem & Constraints

###### Problem

The system requires a cloud platform capable of supporting a distributed microservices architecture, asynchronous messaging, and scalable data storage, while ensuring high availability and low latency.

###### Context

The application consists of multiple independent microservices (Auth, Bicycle CRUD, Geolocation, Reservations, Events.) communicating through asynchronous events and REST APIs. It must handle user requests from frontend clients.

###### Scope

Applies to the entire system infrastructure, including all microservices and supporting components.

###### Constraints

- Must support containerized deployments (Docker-based services).
- Must provide networking capabilities for inter-service communication.
- Must support message broker deployment (RabbitMQ).
- Must support scalable database solutions (MongoDB and PostreSQL).
- Must ensure high availability and fault tolerance.
- Must allow secure access control and authentication mechanisms.

###### Assumptions

- The team has prior experience with AWS services and tooling.
- The system will be deployed in a cloud-native manner.
- Traffic is expected to grow over time, requiring scalability.

---

##### Solution Analysis

###### Solution Architecture

The system is deployed on AWS using the following components:

- **Compute Layer**
  - Microservices are deployed as Docker containers, using Kubernetes with EKS.
  - Each service runs independently and can scale horizontally.

- **Messaging Layer**
  - RabbitMQ is deployed within AWS (containerized), handling asynchronous communication between services.

- **Database Layer**
  - MongoDB is deployed as a managed instance 
  - RDS is used to deploy PostgreSQL

- **Networking**
  - Services communicate within a Virtual Private Cloud (VPC).
  - Load balancers distribute incoming traffic to services.

- **Security**
  - Environment variables and secrets are managed securely.

---

###### Rationale

AWS was chosen over other cloud providers (such as GCP or Azure) primarily due to the team’s familiarity and experience with its ecosystem, reducing the learning curve and development time.

Additionally, AWS offers mature and widely adopted services that align well with the system’s architecture, including container orchestration, networking, and scalable infrastructure.

Compared to alternatives, AWS provides greater flexibility in configuring infrastructure components, which is important for this event-driven architecture.

The decision prioritizes rapid development, operational reliability, and scalability, while minimizing onboarding and infrastructure risks.

---

### 6.2.4 Amazon EKS
 
#### ADR-01: Amazon Elastic Kubernetes Service (EKS) for Microservices Orchestration
 
##### Architectural Decision
 
It is decided to use **Amazon Elastic Kubernetes Service (EKS)** as the container orchestration platform for deploying and managing all microservices in the Red Bicicletas system.
 
The following microservices will be deployed as pods within the EKS cluster:
 
| Service | Technology | Port | Database |
|---------|------------|------|----------|
| Auth Service | FastAPI (Python) | 8000 | PostgreSQL |
| Bicycle Service | FastAPI (Python) | 8001 | PostgreSQL |
| Rental Service | Go + Gin | 8002 | PostgreSQL |
| Events Service | FastAPI (Python) | 8003 | PostgreSQL |
| Geolocation Service | FastAPI (Python) | 8004 | MongoDB |
 
Additionally, RabbitMQ will be deployed within the cluster for asynchronous messaging between the Rental and Bicycle services.
 
---
 
##### Impacts and Implications
 
EKS enables independent horizontal scaling of each microservice based on its own load profile, which is critical for a system where the Auth service handles login bursts, the Rental service handles concurrent operations, and the Geolocation service processes continuous IoT location updates. Its self-healing capabilities automatically restart failed pods, ensuring high availability without manual intervention. Rolling update strategy enables zero-downtime deployments. Native integration with AWS ALB, IAM, CloudWatch, and Secrets Manager reduces operational overhead. Both Kubernetes and the EKS control plane are industry standards with long-term viability and a rich ecosystem of tools (Helm, Prometheus, Grafana).
 
The main trade-off is the control plane cost (~$73/month) and the learning curve associated with Kubernetes concepts. These are mitigated by the use of managed node groups, AWS support, and the team's existing Docker experience as a foundation.
 
---
 
##### Problem & Constraints
 
###### Problem
 
The system requires a robust platform to deploy, manage, and scale five independent microservices that handle bicycle rental operations, supporting independent scaling, high availability, zero-downtime deployments, efficient resource utilization, centralized monitoring, and secure inter-service communication.
 
###### Context
 
Red Bicicletas is built using a microservices architecture with different technology stacks per service. Each service must be independently deployable and scalable. The infrastructure is deployed on AWS within a single Availability Zone to optimize costs during the initial phase.
 
###### Scope
 
Applies to all five microservices (Auth, Bicycle, Rental, Events, Geolocation) and the RabbitMQ message broker. Does not apply to database hosting (covered by RDS/DocumentDB decisions), frontend hosting (S3), or external API integrations (Google OAuth, Leaflet).
 
###### Constraints
 
- AWS is the mandatory cloud provider.
- Limited budget for initial deployment phase.
- Single AZ deployment to reduce costs.
- Small development team with Docker experience.
- Must be operational within the project timeline.
 
###### Assumptions
 
- Team can learn Kubernetes basics given their Docker experience.
- Traffic will grow gradually, allowing time to optimize scaling policies.
- FastAPI and Go containers are stateless, enabling horizontal scaling.
- Single AZ is acceptable for the MVP phase.
 
---
 
##### Solution Analysis
 
###### Solution Architecture
 
The EKS cluster is deployed within a private subnet inside a VPC. An API Gateway handles incoming HTTPS traffic and routes requests to the appropriate microservice pods. Databases are deployed in a separate database subnet, isolated from the compute layer. RabbitMQ runs as a pod within the cluster.
 
**Cluster configuration:**
 
| Parameter | Value |
|-----------|-------|
| Kubernetes Version | 1.28+ |
| Node Type | t3.medium |
| Node Count | 3 (min: 2, max: 5) |
| Namespace | red-bicicletas |
| Ingress Controller | AWS Load Balancer Controller |
 
**Pod resource allocation:**
 
| Service | CPU Request | CPU Limit | Memory Request | Memory Limit | Replicas |
|---------|-------------|-----------|----------------|--------------|----------|
| auth-service | 256m | 512m | 512Mi | 1Gi | 2 |
| bicycle-service | 256m | 512m | 512Mi | 1Gi | 2 |
| rental-service | 256m | 512m | 512Mi | 1Gi | 2 |
| events-service | 256m | 512m | 512Mi | 1Gi | 2 |
| geolocation-service | 256m | 512m | 512Mi | 1Gi | 2 |
| rabbitmq | 512m | 1000m | 1Gi | 2Gi | 1 |
 
###### Rationale
 
Amazon EKS was selected after evaluating four alternatives:
 
| Criteria | Weight | ECS | EKS | K8s Self-Managed | Lambda |
|----------|--------|-----|-----|------------------|--------|
| Portability | 20% | 2 | 5 | 5 | 1 |
| AWS Integration | 20% | 5 | 4 | 2 | 5 |
| Operational Complexity | 15% | 4 | 3 | 1 | 5 |
| Scalability | 15% | 4 | 5 | 5 | 5 |
| Cost | 15% | 4 | 3 | 3 | 4 |
| Ecosystem / Community | 15% | 3 | 5 | 5 | 3 |
| **Weighted Total** | **100%** | **3.55** | **4.10** | **3.35** | **3.65** |
 
**Amazon ECS** was discarded due to vendor lock-in and limited portability — skills and configurations are not transferable outside AWS.
 
**Kubernetes Self-Managed on EC2** was discarded due to excessive operational overhead — the team would be responsible for control plane upgrades, security patching, and cluster maintenance, which is not justified for the team size.
 
**AWS Lambda** was discarded because it would require a complete architectural redesign of the stateful microservices and introduces cold start latency that conflicts with the response time requirements.
 
**Amazon EKS** was selected because it provides the optimal balance between industry-standard portability, AWS-native integration, and ecosystem richness, at an acceptable operational complexity for a team with Docker experience.

---

# 7. Components Diagram

![Untitled Diagram-1  Diagrama de Componentes - Red Bicicletas v2 drawio](https://github.com/user-attachments/assets/f735f0a8-3ed2-4bf1-9890-3e970f0c81f2)

---

# 8. Architecture Diagram

![Untitled Diagram-2  Diagrama Arq drawio](https://github.com/user-attachments/assets/0bbd6050-3283-4196-8b18-5f652dc91bef)
