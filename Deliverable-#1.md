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


# 2. Non-Functional Requirements


# 3. Quality of Service (QoS) Targets (Associated to Non-functional Requirements)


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





