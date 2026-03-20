**Participants**

* Miguel Hoyos
* Esteban Muriel
* Jerónimo Perez
* Alexander Peláez
* Emanuel Patiño

# 1. Functional Requirements

## 1.1 Bicycles CRUD

|   FR ID  | Title | Description |
|----------|-------|-------------|
| FR-01 | Register new bicycle | The system must allow registering a new bicycle with the fields: id, brand, type (Cross / Mountain Bike / Route), color and status. |
| FR-02 | List bicycles | The system must display a list of all registered bicycles with their attributes: id, brand, type, color and status. |
| FR-03 | Get bicycle detail | The system must allow querying the detail of a specific bicycle by its id. |
| FR-04 | Filter bicycles by type and status | The system must allow filtering the bicycle list by type (Cross / Mountain Bike / Route) and by status (available / unavailable). |
| FR-05 | Edit bicycle data | The system must allow modifying the data of an existing bicycle: brand, type, color and status. The id field cannot be modified once registered. |
| FR-06 | Change bicycle status | The 'status' field must automatically switch between 'available' and 'unavailable', respecting the status assigned by the rental service. |
| FR-07 | Delete bicycle without active rental | The system must allow deleting a bicycle as long as it has no active rental. A confirmation must be requested before proceeding, and deletion must be blocked if the bicycle is currently rented. |
| FR-08 | Protect operations with JWT authentication | All CRUD operations must require authentication. Requests without a valid JWT token must be rejected. |

## 1.2 Events CRUD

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
| FR-31 | Register bike location         | The system must allow registering or updating the geographical position of a bike using GPS coordinates (latitude and longitude), including a timestamp and the bike ID. |
| FR-32 | Get current bike location      | The system must allow retrieving the latest known location of a specific bike using its identifier. |
| FR-33 | Get active bikes locations     | The system must allow retrieving the locations of all active bikes |

# 2. Non-Functional Requirements

| ID | Title | Description |
|----|-------|-------------|
| NFR-01 | Security and authentication | All endpoints must require a valid JWT token. Passwords must be stored using secure hashing algorithms (Argon2, bcrypt or PBKDF2) with a unique salt per user. All communications must use HTTPS with TLS 1.2 or higher. Authentication endpoints must limit login attempts to 5 per minute per IP address. |
| NFR-02 | Input validation and sanitization | All services must validate and sanitize input data to prevent SQL injection and other attacks. Invalid or incomplete requests must be rejected before reaching the business logic layer. |
| NFR-03 | Standard error handling | All services must return standard HTTP codes (200, 201, 400, 401, 403, 404, 500) with descriptive error messages in JSON format for all failure cases. No internal stack traces or system details may be exposed to the client. |
| NFR-04 | Performance and response time | Login, token validation and geolocation queries must respond in 300ms or less at the 95th percentile. General listing and CRUD operations must respond in 500ms or less under normal conditions. |
| NFR-05 | Availability | All microservices must maintain a minimum monthly availability of 99.9% and support at least 500 concurrent authentication requests per second under normal operating conditions. |
| NFR-06 | Scalability and concurrent access | The system must support between 500 and 2000 active bicycles reporting location simultaneously, and multiple concurrent users performing operations without data corruption or service degradation. |
| NFR-07 | Data persistence and integrity | All microservices must store data in persistent databases that guarantee durability and recovery in case of failure. Each service must prevent duplicate or conflicting records within its domain. |
| NFR-08 | Service independence and deployability | Each microservice must be independently deployable and scalable without affecting the availability or behavior of other services in the system. |
| NFR-09 | Pagination and eventual consistency | All listing endpoints must support pagination with a default page size of 10 records. Geolocation updates may apply eventual consistency, as small delays in map refresh are acceptable. |
| NFR-10 | Observability and test coverage | Each microservice must maintain a minimum automated test coverage of 80%. Security events (login, failed attempts, token generation) must be logged and retained for a minimum of 90 days. All services must support API versioning for backward compatibility. |

# 3. Quality of Service (QoS) Targets (Associated to Non-functional Requirements)

| ID | Title | QoS Attribute | Description |
|----|-------|---------------|-------------|
| QoS-01 | Security Enforcement (NFR-01) | Security | To fulfill NFR-01, all services must enforce JWT token validation on every request, apply bcrypt/Argon2 password hashing, use HTTPS/TLS 1.2+, and block IPs exceeding 10 failed login attempts per minute. |
| QoS-02 | Input Protection (NFR-02) | Security / Reliability | To fulfill NFR-02, all input data must be validated and sanitized before reaching business logic. Any request containing malicious patterns must be rejected with a 400 response before database interaction. |
| QoS-03 | Error Predictability (NFR-03) | Reliability | To fulfill NFR-03, all services must return consistent HTTP status codes and structured JSON error bodies. No service may expose internal stack traces, database errors, or system details to the client. |
| QoS-04 | Response Time Targets (NFR-04) | Performance | To fulfill NFR-04, authentication and geolocation endpoints must achieve p95 ≤ 200ms. CRUD and listing operations must achieve p95 ≤ 500ms under normal load conditions. |
| QoS-05 | Availability Targets (NFR-05) | Availability | To fulfill NFR-05, all microservices must maintain ≥ 99.9% monthly uptime and sustain at least 500 concurrent authentication requests per second without degradation. |
| QoS-06 | Scalability Thresholds (NFR-06) | Scalability | To fulfill NFR-06, the system must handle between 500 and 2000 active bicycles reporting location simultaneously, and scale horizontally when concurrent user load increases significantly. |
| QoS-07 | Data Durability (NFR-07) | Reliability | To fulfill NFR-07, all microservices must persist data in durable databases with recovery guarantees. Each service must enforce uniqueness constraints to prevent duplicate or conflicting records. |
| QoS-08 | Deployment Independence (NFR-08) | Maintainability | To fulfill NFR-08, each microservice must be independently deployable via CI/CD pipelines. Deploying or restarting one service must not affect the availability or behavior of any other service. |
| QoS-09 | Pagination and Consistency (NFR-09) | Performance / Usability | To fulfill NFR-09, all listing endpoints must return paginated responses (default: 10 records per page). Geolocation updates may use eventual consistency, tolerating small delays in map refresh to optimize throughput. |
| QoS-10 | Observability and Quality Gates (NFR-10) | Maintainability | To fulfill NFR-10, each microservice must maintain ≥ 80% automated test coverage. Security events must be logged and retained for ≥ 90 days. All APIs must support versioning to guarantee backward compatibility. |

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

<img width="1005" height="2589" alt="tPPVRzf85CNV_Ickyh19TfEGPBMx4XAx2M2oj52eCKshggh6zeLECupfp1YAgdxt3iFOYLKdsFsZeBx4iUVEvSpl7Awva8e8bSoOGq8L2nXB5CvSFw8XdHEkOEzos8Khed19Ldj0PFf_lgX9Rn16A1OqH5FLfE4gP6WVEHyIJ13sF184LFMVcvBqnec88W6HQDkqc-jbVN6SHWCyd5AfKA" src="https://github.com/user-attachments/assets/23e8fdd1-6a0e-4cdb-8256-2e8004a026e5" />



## 5.2 Events

![hP1FQyCm3CNl_XIYzz9x8QCBoSfWWsxzSzTi3GofdSbsIndxxajKTtIqos7q54VwyPxUcuM87DEsKQYZPrW7OjLs8wjjYox2w7xn27ECjCV3232Sth-XUaVTvzbgze5uPpK9A-FbSQ0CHdp3G2UwAeMfIgMA0ZQMzaS-G56e_WuOtvtSfZ2lLp0XsQiyxFVd3bDuyBn7Di3qaIX4TRxjwQgSmaiYFa1MgaeONwZ87pJsGk3y](https://github.com/user-attachments/assets/96b68c74-2f06-456c-8f08-5ecf67a2f9c8)

## 5.3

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

> Covers: FR-31, FR-32, FR-33

<img width="1068" height="680" alt="image" src="https://github.com/user-attachments/assets/24fb545c-2584-4600-b399-304e78de6f1d" />

