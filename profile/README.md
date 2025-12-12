<p align="center">
<img src="./imgs/UNAL.png" width="200">
</p>
<h2 align="center"><small>Prototype 4</small></br> <big>RunPath</big></br>Team 2B</h2>

# Team

- Samuel Josué Vargas Castro
- Daniel Felipe Soracipa
- Juan Esteban Cárdenas Huertas
- Juan David Ardila Diaz
- Martin Moreno Jara
- Juan José Medina Guerrero
- Sergio Enrique Vargas Pedraza

# Software System

## Run Path

<p align="center">
<img src="./imgs/Logo.png" width="100">
</p>

RunPath is a platform that helps users discover nearby jogging routes throughout
the city of Bogotá. By using their current location, users can explore an
interactive map that displays the closest jogging paths and view detailed
information such as total distance, estimated duration, and route layout. The
system also allows users to receive personalized notifications and reminders to
stay active.

Available both on the web and as a mobile application, RunPath provides a simple
and engaging way to promote outdoor exercise and healthy habits in urban
environments.

# Architectural Structures

## Component and Connector (C&C) Structure

### C&C View

<p align="center">
<img src="./imgs/cc_view_prototype4.jpg">
</p>

### Components Description

#### `runpath-frontend-ssr`

- **Technology:** React + Next.js (JavaScript)
- **Description:** RunPath system's web interface that allows users to register,
  log in, view available routes, and check their progress. It communicates with
  the API Gateway to consume backend services.

---

#### `runpath-mobile`

- **Technology:** Kotlin (Jetpack Compose)
- **Description:** RunPath's native mobile application that replicates and
  complements the web frontend's functionality. It provides an optimized
  experience for Android devices and communicates with the API Gateway for all
  operations.

---

#### `runpath-login`

- **Technology:** Python (FastAPI)
- **Description:** Service responsible for authentication and user management of
  the RunPath system. It exposes its functionalities through the API Gateway.

---

#### `runpath-routes`

- **Technology:** Node.js (Express)
- **Description:** Microservice responsible for **route management**. It handles
  route creation and management. It also allows users to track and finalize
  routes.

---

#### `runpath-distance`

- **Technology:** Python (FastAPI)
- **Description:** Service responsible for calculating distances between
  geographical points and analyzing route-related metrics. It communicates with
  other services through the API Gateway.

---

#### `runpath-notifications`

- **Technology:** Java (Spring Boot)
- **Description:** Microservice responsible for sending email notifications and
  reminders to users. It processes messages coming from the RabbitMQ broker
  (emitted by `runpath-routes`) and generates additional scheduled
  notifications.

---

#### `runpath-notifications-queue`

- **Technology:** RabbitMQ
- **Description:** Messaging middleware that acts as an asynchronous
  intermediary between `runpath-routes` and `runpath-notifications`. It receives
  route completion events and delivers them for subsequent processing and user
  notification.

---

#### `API Gateway`

- **Technology:** Express Gateway
- **Description:** Internal gateway that receives requests from the mobile
  reverse proxy and the web frontend. It is responsible for orchestrating
  requests to the internal microservices, handling authentication and
  authorization.

---

#### `mobile-reverse-proxy`

- **Technology:** Nginx
- **Description:** Responsible for exposing a public endpoint for the mobile
  interface component. It masks direct access to the API Gateway and keeps
  backend services hidden from mobile users, controlling and redirecting traffic
  from the mobile client to the API Gateway.

---

#### `load-balancer-web-proxy-waf`

- **Technology:** nginx
- **Description:** Acts as a reverse proxy and Web Application Firewall (WAF).
  It exposes a public endpoint for web access, masks the location and address of
  the web frontend, API Gateway, and backend services from web users, and
  provides a boundary for incoming requests to mitigate potential DoS attacks.

---

#### `load-balance-auth`

- **Technology**: nginx
- **Description**: Acts as a load balancer for the authentication services that
  are replicated to ensure traffic distribution among the instances.

---

#### Summary Table — Components Overview

|         **Component**         |        **Technology**        |                                            **Primary Responsibility**                                            |                                   **Key Interactions**                                   |
| :---------------------------: | :--------------------------: | :--------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------: |
|    `runpath-frontend-ssr`     | React + Next.js (JavaScript) |                     Web system interface; allows users to log in, register, and view routes.                     |                    Communicates with the API Gateway via HTTP/HTTPS.                     |
|       `runpath-mobile`        |   Kotlin (Jetpack Compose)   | Native mobile application replicating web frontend functionalities and enabling route tracking and finalization. |                    Communicates with the API Gateway via HTTP/HTTPS.                     |
|        `runpath-login`        |       Python (FastAPI)       |                                       Authentication and user management.                                        |                        Connected to the API Gateway via GraphQL.                         |
|       `runpath-routes`        |      Node.js (Express)       |                               Route management (creation, tracking, finalization).                               | Communicates with `runpath-distance` via API Gateway and publishes messages to RabbitMQ. |
|      `runpath-distance`       |       Python (FastAPI)       |                                Calculation of distances and geographical metrics.                                |               Communicates with `runpath-routes` through the API Gateway.                |
|    `runpath-notifications`    |      Java (Spring Boot)      |                                    Sending email notifications and reminders.                                    |                Consumes messages from RabbitMQ and sends emails to users.                |
| `runpath-notifications-queue` |           RabbitMQ           |                           Asynchronous message queue between routes and notifications.                           |  Receives events from `runpath-routes` and distributes them to `runpath-notifications`.  |
|         `API Gateway`         |       Express Gateway        |                         Backend entry point; manages authentication and routes requests.                         |      Connects mobile reverse proxy and web frontend with all backend microservices.      |
|    `mobile-reverse-proxy`     |            Nginx             |                   Public entry point for mobile users. Masks the API Gateway to mobile users.                    |              Redirects the request from mobile frontend to the API Gateway.              |
| `load-balancer-web-proxy-waf` |            Nginx             |              Public entry point for web users. Masks the web frontend and limits incoming requests.              | Redirects the requests from web brower to web frontend and stops potential DoS attacks.  |
|      `load-balance-auth`      |            Nginx             |                   Distribute the authentication requests between the authentication-containers                   |          Redirects the requests from API Gateway to the authentication service           |

### Connector Description

#### Authentication Service Connectors

1. **Connector to Firebase Authentication via SDK**

   - **Components:** runpath-login (FastAPI) ↔ firebase-authentication
     (Firebase)
   - **Protocol:** Firebase SDK
   - **Communication:** Client → Server, Synchronous Request/Response

2. **REST Connector with Firebase Authentication (Firebase Auth REST API)**

   - **Components:** runpath-login (FastAPI) ↔ firebase-authentication
     (Firebase)
   - **Protocol:** HTTP/REST
   - **Communication:** Client → Server, Synchronous Request/Response

3. **Connector to Document NoSQL Database**
   - **Components:** firebase-authentication (Firebase) ↔ user-db (Firebase
     Service)
   - **Protocol:** Firebase Native Connectors
   - **Communication:** Client → Server, Synchronous Request/Response

---

#### Routes Service Connectors

1. **TCP Connector to Relational Database**

   - **Components:** runpath-routes (Node.js) ↔ geography-db (PostgreSQL +
     PostGIS)
   - **Protocol:** TypeORM over TCP/PostgreSQL
   - **Communication:** Client → Server, Synchronous Request/Response

2. **AMQP Connector with Messaging Broker**
   - **Components:** runpath-routes (Node.js) → runpath-notifications-queue
     (RabbitMQ)
   - **Protocol:** AMQP
   - **Communication:** Unidirectional, Asynchronous Communication (publish)

---

#### Notifications Service Connectors

1. **AMQP Connector with Messaging Broker**
   - **Components:** runpath-notifications (SpringBoot) →
     runpath-notifications-queue (RabbitMQ)
   - **Protocol:** AMQP
   - **Communication:** Unidirectional, Asynchronous Communication (consume)

---

#### Presentation Service Connectors (Frontend and Mobile)

1. **HTTP Connector with API Gateway**

   - **Components:** runpath-frontend (Next.js) ↔ API Gateway (Express Gateway)
   - **Protocol:** HTTP
   - **Communication:** Client → Server, Synchronous Request/Response
   - **Description:** Allows the web interface to interact with the system's
     microservices through the gateway.

2. **HTTP Connector with Reverse Proxy and Waf**

   - **Components:** runpath-frontend (Next.js) ↔ load-balancer-web-proxy-waf
     (Nginx)
   - **Protocol:** HTTP
   - **Communication:** Client → Server, Synchronous Request/Response
   - **Description:** Enables communication with the load-balancer-web-proxy-waf
     component, acting as an intermediary between web frontend and web client.

3. **HTTP Connector with Reverse Proxy (Mobile)**

   - **Components:** runpath-mobile (Kotlin) ↔ mobile-reverse-proxy (Nginx)
   - **Protocol:** HTTP
   - **Communication:** Client → Server, Synchronous Request/Response
   - **Description:** Allows the mobile application to communicate with the
     reverse proxy, intermediary between mobile frontend and api gateway.

4. **Local invocation connector to Relational Database**
   - **Components:** runpath-mobile-frontend (Kotlin + Jetpack Compose) ↔
     local-mobile-db (SQLite with Room)
   - **Protocol:** Local invocation (ORM / SQLite)
   - **Communication:** Local, synchronous
   - **Description:** Enables direct data persistence and retrieval within the
     mobile device. The `runpath-mobile-frontend` component accesses the local
     SQLite database through the Room ORM, without involving any network
     communication.

---

#### API Gateway Connectors

1. **HTTP/GraphQL Connector with Load Balancer**

   - **Components:** API Gateway (Express Gateway) ↔ load-balance-auth (Nginx)
   - **Protocol:** HTTP
   - **Communication:** Bidirectional

2. **HTTP/REST Connector with Routes Service**

   - **Components:** API Gateway (Express Gateway) ↔ runpath-routes (Node.js)
   - **Protocol:** HTTP/REST
   - **Communication:** Bidirectional, Synchronous Request/Response

3. **HTTP/REST Connector with Distance Service**

   - **Components:** API Gateway (Express Gateway) ↔ runpath-distance (FastAPI)
   - **Protocol:** HTTP/REST
   - **Communication:** Client → Server, Synchronous Request/Response

4. **HTTP Connector with Notification Service**
   - **Components:** API Gateway (Express Gateway) ↔ runpath-notifications
     (SpringBoot)
   - **Protocol:** HTTP
   - **Communication:** Bidirectional, Synchronous Request/Response

---

#### Security componentes connectors

1. **HTTP Connector with web frontend**

   - **Components:** load-balancer-web-proxy-waf (Nginx) ↔ runpath-frontend
     (Next.js)
   - **Protocol:** HTTP
   - **Communication:** Bidirectional, Synchronous Request/Response

2. **HTTP Connector with web client**

   - **Components:** load-balancer-web-proxy-waf (Nginx) ↔ web client
   - **Protocol:** HTTP
   - **Communication:** Bidirectional, Synchronous Request/Response

3. **HTTP Connector with mobile frontend**

   - **Components:** mobile-reverse-proxy (Nginx) ↔ runpath-mobile-frontend
     (Kotlin + Jetpack Compose)
   - **Protocol:** HTTP
   - **Communication:** Bidirectional, Synchronous Request/Response

4. **HTTP Connector with api gateway**
   - **Components:** mobile-reverse-proxy (Nginx) ↔ API Gateway (Express
     Gateway)
   - **Protocol:** HTTP
   - **Communication:** Bidirectional, Synchronous Request/Response

---

#### Messaging Broker Connectors

1. **AMQP Connector with Notifications Service**

   - **Components:** runpath-broker (RabbitMQ) → runpath-notifications (Spring
     Boot)
   - **Protocol:** AMQP
   - **Communication:** Unidirectional, Asynchronous Communication (consume)

2. **AMQP Connector with Routes Service**
   - **Components:** runpath-routes (Node.js) → runpath-notifications-queue
     (RabbitMQ)
   - **Protocol:** AMQP
   - **Communication:** Unidirectional, Asynchronous Communication (publish)

---

#### Performance components connectors

1. **HTTP/GraphQL Connector with Authentication**
   - **Components:** load-balance-auth (Nginx) ↔ runpath-login (FastAPI)
   - **Protocol:** HTTP/GraphQL
   - **Communication:** Bidirectional

---

#### Client Connectors

##### Web Client Connectors

1. **HTTP Connector with the SSR Presentation Component**
   - **Components:** Web Browser ↔ load-balancer-web-proxy-waf (Nginx)
   - **Protocol:** HTTP
   - **Communication:** Client→Server, Synchronous Request/Response

##### Mobile Client Connectors

1. **Local Invocation Connector with the Mobile Component**
   - **Components:** Mobile Client ↔ runpath-mobile (Kotlin + Jetpack Compose)
   - **Protocol:** Local Invocation
   - **Communication:** Local, In-process

### Architectural Style

#### Microservices Architecture

The system adopts a microservices architectural style, characterized by a
distributed structure in which functionality is decomposed into small,
independently deployable services. Each microservice encapsulates a specific
business capability — such as user authentication, route management, distance
computation, or notification delivery — and interacts with others through
well-defined communication interfaces (e.g., HTTP/REST, GraphQL). Additionally,
an API Gateway serves as the system’s orchestration and entry point, managing
client requests, enforcing security policies, and coordinating service
interactions to ensure consistency and scalability.

### Architectural Patterns

#### Broker Pattern

RunPath implements the Broker architectural pattern through the use of RabbitMQ.
This pattern supports asynchronous communication between services — in this
case, runpath-routes publishes events (such as completed routes) that are
consumed by runpath-notifications for email delivery.

The broker acts as an intermediary that decouples producers and consumers.

#### API Gateway Pattern

The system applies the API Gateway pattern using Express Gateway. This component
serves as a single entry point for all external clients (web and mobile),
handling authentication, routing, and request orchestration across multiple
microservices. The pattern simplifies client interactions by centralizing access
and focuses on orchestrating and redirecting the overall system flow.

#### Secure Channel Pattern

The RunPath System applies the Secure Channel Pattern. This is evidenced by the
connector provided for the web frontend, ensuring that all messages are
exchanged through the HTTPS protocol, which encrypts and validates all requests
and responses. The pattern protects user credentials and sensitive information
from potential attackers eavesdropping on the communication channel.

#### Reverse Proxy Pattern

The RunPath System applies the Reverse Proxy Pattern. In the system, two reverse
proxies are implemented for the public endpoints (one for the web client and one
for the mobile client). These proxies mediate communication between the clients
and the system in a secure manner, redirecting requests to their corresponding
components and masking all internal infrastructure, including the API Gateway.
The pattern protects the system from attempts to scan or attack internal
services.

#### Load Balancer Pattern

The RunPath System applies the Load Balancer Pattern. In the system, there are
two load balancers for the following services: Authentication and frontend-ssr.
They are in charge of handles messages from various clients in order to
distributed them among the computations available for each service.

#### WAF Pattern

The RunPath System applies the Web Application Firewall (WAF) Pattern. The
system integrates a WAF within the reverse proxy at the web client entry point,
establishing a boundary on incoming requests from the same IP address within a
given time interval, and displaying a locked window with a warning when the rule
is triggered. The pattern protects the web frontend component from potential
Denial of Service (DoS) attacks.

## Deployment Structure

### Deployment view

<p align="center"> <img src="./imgs/deploy_view_prototype4.drawio.png" width="750"> </p>

### Description of Architectural Elements and Relations

#### Execution Environments

1. **Android Smartphone**

   - Hosts the `runpath-mobile-frontend` application, developed in Kotlin with
     Jetpack Compose.
   - Includes a local SQLite database (`local-mobile-db` via Room ORM) for
     caching routes and user progress offline.
   - Communicates securely with the API Gateway over HTTPS to access backend
     services.
   - Supports offline operations and periodic synchronization with central
     services.

2. **Server**

   - Host containing multiple Docker containers representing backend
     microservices and supporting components.
   - Containers communicate internally through a shared virtual network for
     isolation and controlled inter-service access.

   **Contained Elements:**

   - **osrm-colombia**  
     _Deployed Component:_ `runpath-distance`  
     _Description:_ Computes distances and geospatial metrics using OSRM,
     communicating with the Routes Service via the API Gateway.

   - **authentication-service** _Deployed Component:_ `runpath-login`  
     _Description:_ Handles user authentication and session management;
     integrates with Firebase for identity services.

   - **authentication-service-1** _Deployed Component:_ `runpath-login`  
     _Description:_ Handles user authentication and session management;
     integrates with Firebase for identity services.

   - **authentication-service-2** _Deployed Component:_ `runpath-login`  
     _Description:_ Handles user authentication and session management;
     integrates with Firebase for identity services.

   - **routes-postgres**  
     _Deployed Component:_ `geography-db`  
     _Description:_ Stores route and geospatial data using PostgreSQL with
     PostGIS extensions.

   - **routes_app**  
     _Deployed Component:_ `runpath-routes`  
     _Description:_ Manages route creation, retrieval, updates, and publishing
     events to RabbitMQ.

   - **rabbit**  
     _Deployed Component:_ `runpath-notifications-queue`  
     _Description:_ Message broker enabling asynchronous, decoupled
     communication between Routes and Notifications services.

   - **notification-service**  
     _Deployed Component:_ `runpath-notifications`  
     _Description:_ Processes messages from RabbitMQ and sends user
     notifications via email.

   - **api-gateway**  
     _Deployed Component:_ `API Gateway`  
     _Description:_ Single entry point for frontends; handles routing,
     authentication, and request orchestration to backend services.

   - **runpath_frontend**  
     _Deployed Component:_ `runpath-web-frontend-ssr`  
     _Description:_ Web frontend (Next.js SSR) providing user interfaces for
     browsing and managing routes.

   - **frontend-ssr-1**  
     _Deployed Component:_ `runpath-web-frontend-ssr`  
     _Description:_ Web frontend (Next.js SSR) providing user interfaces for
     browsing and managing routes.

   - **frontend-ssr-2**  
     _Deployed Component:_ `runpath-web-frontend-ssr`  
     _Description:_ Web frontend (Next.js SSR) providing user interfaces for
     browsing and managing routes.

   - **mobile_nginx**  
     _Deployed Component:_ `mobile-reverse-proxy`  
     _Description:_ Mobile reverse proxy (Nginx), intermediary between mobile
     frontend component and API Gateway.

   - **reverse-proxy**  
     _Deployed Component:_ `load-balancer-web-proxy-waf`  
     _Description:_ Web reverse proxy and waf (Nginx), intermediary between web
     frontend component and web client.

   - **loki, promtail, grafana**  
     _Deployed Component:_ Observability stack  
     _Description:_ Aggregates logs and metrics; provides monitoring dashboards
     and runtime diagnostics for all containers.

   - **load-balance-auth**  
     _Deployed Component:_ `load-balance-auth`  
     _Description:_ Distributed traffic from authentication requests between the
     computations available for the service.

   - **ngin-tls-gateway**  
     _Deployed Component:_ TLS stack  
     _Description:_ Provides the TLS certificates for the HTTPS connector.

3. **Firebase Cloud Services**
   - Provides external cloud services:
     - `firebase-authentication`: user authentication and authorization.
     - `user-db`: NoSQL persistence for user profiles and credentials.
   - Communicates with the authentication-service via REST and SDK connectors.
   - Ensures secure and scalable user management outside the main server
     environment.

#### Network Schema

1. **db_net (172.30.0.0/16):** Private network dedicated to data management.
   Contains data components and services that exchange and manage information.
2. **backend_net (172.28.0.0/16):** Private network dedicated to handling
   service requests. Contains backend services and the API Gateway to enable the
   exchange of service requests and responses.
3. **orchestration_net (172.29.0.0/16):** Private network dedicated to managing
   the redirection of requests between entry points and the API Gateway.
   Contains the web frontend, API Gateway, and mobile reverse proxy.
4. **frontend_net (172.27.0.0/16):** Private network dedicated to enabling the
   exchange of requests between the web frontend component and the web reverse
   proxy.
5. **public_net (172.26.0.0/16):** Public network that contains the reverse
   proxies, allowing public access only to these components.

### Architectural Patterns

#### Network Segmentation Pattern

The RunPath System applies the Network Segmentation Pattern. Each system tier is
isolated within a private network, allowing communication only between
components in adjacent network layers. This prevents access to private
components even if an attacker gains information about their locations. The
pattern prevents unauthorized entities from sending direct requests to backend
components, protecting them from direct attacks.

#### Service Replication Pattern

The RunPath System applies the Service Replication Pattern.  
This pattern involves deploying multiple identical instances of key services or
components, allowing requests to be processed in parallel and reducing the load
on individual nodes.  
In the system, both _runpath-web-frontend_ and _runpath-login_ are replicated
into several instances, enabling the load balancers to distribute requests
dynamically.  
This replication increases the system’s throughput, fault tolerance, and overall
performance under high-demand conditions.

## Layered Structure

### Tier View

<img src="./imgs/tier_view_prototype3.drawio (2).png"/>

#### Elements description

##### `Tier 0 — Security`

- **`web-proxy-waf (Nginx)`**: Acts as a reverse proxy and Web Application
  Firewall (WAF) for the web client. It exposes the public endpoint, masks the
  web frontend, and mitigates attacks (e.g., DoS).

##### `Tier 1 — Presentation`

- `Frontend Web (NextJS SSR)`: web interface implementing Server-Side Rendering;
  consumes APIs via the API Gateway.
- `Frontend Mobile (Kotlin)`: native Android app that provides the mobile UI;
  can operate online and keep a local DB (mobile-db) for sync/offline.

##### `Tier 2 — Edge`

- **`mobile-reverse-proxy (Nginx)`**: Exposes a public endpoint for the mobile
  interface. It masks direct access to the API Gateway and redirects traffic
  from the mobile client.

##### `Tier 3 — Orchestration`

- `API Gateway (Express-gateway)`: unified entry point for frontends. Routes
  requests, applies policies (authentication/authorization), and forwards to
  microservices.

##### `**Tier 4 — Load Balancing**`

- **`Load Balancer (Nginx)`: An internal Nginx component that acts as an
  intermediary to distribute incoming requests to the `Authentication Service`,
  enhancing its scalability and resilience.**

##### `**Tier 5 — Logic**`

- **`Tier 5.1: Logic`**
  - `Authentication Service (Python - FastAPI)`: handles login, token
    issuance/validation, and user management.
- **`Tier 5.2: Logic`**
  - `Routes Service (JS - NestJS)`: manages creation, querying, and filtering of
    routes (core domain). Produces messages to the Messenger Queue for async
    processing.
  - `Distances Service (Python - FastAPI)`: Service responsible for calculating
    distances between geographical points and analyzing route-related metrics.
  - `Notification Service (Java - Spring)`: responsible for notifications
    (email). Consumes messages asynchronously from the messaging Queue.

##### `**Tier 6 — Async Communication**`

- `Messenger Queue (RabbitMQ)`: message broker/queue for decoupling producers
  and consumers. Used for asynchronous tasks (e.g., sending notifications, batch
  processing, events).

##### `**Tier 7 — Data (central persistence / storage)**`

- `geography-db (PostgreSQL)`: relational DB with geospatial capabilities
  (PostGIS implied) for map/route data.
- `user-db (NoSQL)`: flexible-schema store for users/profiles/sessions,
  associated with the Firebase Authentication service.
- `logs-db (Loki)`: logging store for observability/telemetry.

##### `**Tier 8 — Mobile data (local mobile storage)**`

- `mobile-db (SQLite)`: on-device local DB for caching and offline
  operation/synchronization.

#### Relationships description

- **`Web Flow:` `Tier 0 (Security)` receives requests and serves/protects
  `Tier 1 (Frontend Web)`. `Tier 1 (Frontend Web)` in turn consumes data from
  `Tier 3 (Orchestration)`.**
- **`Mobile Flow:` `Tier 1 (Frontend Mobile)` communicates with `Tier 2 (Edge)`.
  This proxy securely forwards requests to `Tier 3 (Orchestration)`.**
- **`Backend Logic Flow:` `Tier 3 (Orchestration)` routes requests directly to
  the services in `Tier 5.2 (Logic)`.**
- **`Authentication Flow:` For authentication, `Tier 3 (Orchestration)` sends
  requests to `Tier 4 (Load Balancer)`, which then distributes them to
  `Tier 5.1 (Logic)`.**
- **`Data Flow:` Services in both `Tier 5.1` and `Tier 5.2` access their
  required data stores in `Tier 7 (Data)`.**
- **`Async Flow:` `Tier 5.2 (Logic)` services publish and/or consume messages
  from `Tier 6 (Async Communication)`.**
- **`Mobile Data Flow:` `Tier 1 (Frontend Mobile)` uses its local DB in
  `Tier 8 (Mobile data)`.**

#### Description of architectural patterns used

##### `N-tier Architecture`

Clear separation into **Security, Presentation, Edge, Orchestration, Load
Balancing, Logic, Data**, and **Async Communication** layers. Helps
responsibility separation, independent deployment and scaling.

##### **`Load Balancing Pattern`**

**Implemented in `Tier 4` to distribute requests to the
`Authentication Service`, improving its scalability and resilience.**

##### `Reverse Proxy Pattern`

Implemented in `Tier 0` and `Tier 2` to securely mediate communication between
clients and the system, redirecting requests and masking the internal
infrastructure.

##### `WAF Pattern`

Applied at the `web-proxy-waf` (Tier 0) to establish a boundary on incoming
requests and protect the web frontend from common attacks like DoS.

##### `Local Cache + Sync`

Mobile local DB (SQLite) suggests an offline/sync pattern: the app functions
with local data and synchronizes with the backend when connectivity is
available.

##### `Centralized Logging / Observability`

logs-db (Loki) indicates centralized log collection for monitoring, tracing and
diagnostics.

---

### Layered View

<img src="./imgs/layers_view_prototype3.drawio (2).png"/>

#### Elements description

#### Frontend Layers

##### `Frontend Web (Next.js SSR)`

- **Layer 1: View Layer (Presentation):** Renders the final UI (HTML/CSS)
  presented to the user, composed of various components.
- **Layer 2: Component (UI Logic):** Contains the reusable React components,
  managing their individual state and handling user interactions (event
  handlers).
- **Layer 3: Business Logic:** Encapsulates client-side business rules and
  application state (e.g., user session, global state) that spans multiple
  components.
- **Layer 4: Data Access:** Manages all communication with the API Gateway,
  handling data fetching (fetching/sending data) and state synchronization.

##### `Frontend Mobile (Kotlin)`

- **Layer 1: View Layer (Presentation):** The UI screens (e.g., Jetpack Compose
  Composables or Android Views) responsible for displaying data and capturing
  user input.
- **Layer 2: Presentation logic (View Model):** The ViewModel layer. It holds
  UI-related state, prepares data for the View, and handles presentation logic,
  surviving configuration changes.
- **Layer 3: Domain Layer:** Contains the core business logic, use cases
  (interactors), and domain models, completely independent of the UI.
- **Layer 4: Data Access:** The repository layer. It abstracts the data sources,
  managing whether to fetch data from the local `mobile-db` (SQLite) or the
  remote API.

#### **`Tier 0: Security Layer`**

##### **`load-balancer-web-proxy-waf (Nginx)`**

- **Layer 1: Reverse Proxy:** Forwards HTTP/HTTPS requests to the `Frontend Web`
  component.
- **Layer 2: WAF Ruleset:** Applies firewall rules (e.g., rate limiting) to
  filter malicious traffic.
- **Layer 3: Caching Layer:** Caches static assets to improve performance.

#### **`Tier 2: Edge Layer`**

##### **`mobile-reverse-proxy (Nginx)`**

- **`Layer 1: Configuration Layer`**: Contains Nginx configuration files that
  define routing rules, security headers, and proxy settings for all incoming
  mobile traffic.

#### **`Tier 3: Orchestration Layer`**

##### `API Gateway (Express-Gateway)`

- **Layer 1: Presentation Layer:** Acts as the **public entry point**; defines
  external API endpoints, handles initial connections, and formats client
  responses.
- **Layer 2: Proxy Layer:** Performs **dynamic routing** of requests to the
  correct backend services and handles tasks like load balancing and basic
  request transformation.
- **Layer 3: Middleware Layer:** Enforces **cross-cutting concerns** such as
  authentication, authorization checks, API rate limiting, and centralized
  logging.
- **Layer 4: Service Integration Layer:** Manages **communication** with the
  backend microservices, handles protocol translation, service composition
  (orchestration), and error centralization.

#### **`Tier 4: Load Balancing Layer`**

##### **`Load Balancer (Nginx)`**

- **`Layer 1: Configuration Layer`**: Defines the upstream server pool (the
  `Authentication Service` instances) and the load balancing strategy (e.g.,
  round-robin, least connections) to be used.

#### **`Tier 5: Logic Layers`**

##### **`Tier 5.1: Logic`**

##### `Authentication Service (Python - FastAPI)`

- **Interface Layer:** Exposes REST APIs for user login, token validation, and
  management.
- **Adapters Layer:** Converts external requests/responses into domain-friendly
  formats; interfaces with databases and external systems.
- **Application Layer:** Coordinates user-related use cases such as login,
  registration, and token refresh.
- **Domain Layer:** Contains the business logic for authentication and identity
  validation.
- **Infrastructure Layer:** Manages repositories, persistence mechanisms, and
  security utilities (e.g., JWT).

##### **`Tier 5.2: Logic`**

##### `Routes Service (NestJS)`

- **Presentation Layer:** Provides REST endpoints and maps incoming requests to
  application use cases.
- **Application Layer:** Implements the logic for route creation, querying, and
  filtering.
- **Domain Layer:** Defines entities (Route, Segment, etc.) and business rules
  for route computation.
- **Infrastructure Layer:** Handles data persistence and integration with
  RabbitMQ for asynchronous messaging.

##### `Distances Service (Python - FastAPI)`

- **Interface Layer:** Exposes REST/GraphQL endpoints for distance calculations
  and metrics.
- **Adapters Layer:** Converts geospatial inputs (e.g., coordinates) into domain
  formats.
- **Application Layer:** Orchestrates use cases, such as "Calculate Distance" or
  "Analyze Route Metric".
- **Domain Layer:** Contains the pure business logic and algorithms for
  geospatial calculations.
- **Infrastructure Layer:** Manages data access (e.g., to `geography-db`) or
  external map APIs.

##### `Notification Service (Java - Spring)`

- **Presentation Layer:** Defines endpoints and queue consumers for receiving
  notification events.
- **Application Layer:** Coordinates notification delivery workflows.
- **Messaging Layer:** Manages communication with RabbitMQ, retries, and message
  routing.
- **Business Layer:** Defines templates, prioritization logic, and delivery
  policies.

#### **`Tier 6: Async Communication`**

##### `Messenger Queue (RabbitMQ)`

- **Connection Layer:** Manages AMQP connections, channels, and connection
  pooling between producers and consumers.
- **Exchange Layer:** Defines message routing logic through exchanges (direct,
  topic, fanout, headers) that route messages to appropriate queues.
- **Queue Layer:** Stores messages persistently or in-memory, manages queue
  properties (durability, exclusivity, auto-delete), and handles message
  acknowledgments.
- **Management Layer:** Provides monitoring, administration interfaces, and
  plugin management for observability and system health checks.

#### **`Tier 7: Data`**

##### `geography-db (PostgreSQL with PostGIS)`

- **Connection Layer:** Manages database connections, connection pooling, and
  session handling for client applications.
- **Query Processing Layer:** Parses, optimizes, and executes SQL queries,
  including geospatial queries with PostGIS extensions.
- **Storage Engine Layer:** Handles physical data storage, indexing (B-tree,
  GiST for spatial data), transaction management (ACID compliance), and
  write-ahead logging (WAL).
- **Extension Layer:** Provides PostGIS geospatial functions, operators, and
  spatial indexing capabilities for geographic data operations.

##### `user-db (NoSQL - Firebase Firestore)`

- **API Layer:** Exposes REST and SDK interfaces for document operations (CRUD)
  and real-time listeners.
- **Document Store Layer:** Manages document-based data storage with flexible
  schemas, collections, and subcollections.
- **Indexing Layer:** Automatically creates and manages indexes for query
  optimization and enforces composite indexes for complex queries.
- **Replication Layer:** Handles data synchronization across distributed nodes,
  ensures consistency, and manages offline persistence with automatic conflict
  resolution.

##### `logs-db (Loki)`

- **Ingestion Layer:** Receives log streams via HTTP API (Promtail, log agents),
  validates, and buffers incoming log data.
- **Indexing Layer:** Creates and manages indexes based on labels (metadata),
  optimized for time-series log queries without full-text indexing.
- **Storage Layer:** Compresses and stores log data in chunks, manages retention
  policies, and handles data compaction.
- **Query Layer:** Processes LogQL queries, performs label filtering,
  aggregation, and returns log results for observability and debugging.

#### **`Tier 8: Mobile Data`**

##### `mobile-db (SQLite)`

- **Connection Layer:** Manages single-user database connections and handles
  file locking for concurrent access in mobile environment.
- **SQL Engine Layer:** Parses and executes SQL queries, manages transactions
  (BEGIN, COMMIT, ROLLBACK), and provides ACID guarantees.
- **Storage Layer:** Handles physical file storage, page-based storage
  management, B-tree indexes, and database file organization.
- **Cache Layer:** Implements in-memory caching of frequently accessed data,
  manages page cache, and optimizes read/write operations for mobile device
  constraints.

#### Description of architectural patterns used

#### `Layered Architecture`

All services follow a layered design principle separating **presentation**,
**application**,**domain**, and **infrastructure** concerns. This promotes
modularity, independent testing, and clear boundaries between logic and
technology.

#### `Hexagonal Architecture (Ports and Adapters)`

Used by the **`Authentication Service`** and **`Distances Service`**, this
pattern isolates core business logic from external dependencies. It defines
“ports” (interfaces) for core logic and “adapters” for connecting to frameworks,
APIs, or databases.

#### `Clean Architecture`

Adopted by the **Routes Service**, ensuring a strict dependency rule — outer
layers depend on inner layers, but not vice versa. It facilitates testability
and maintainability in complex domain logic.

#### `MVVM / Layered Presentation`

Used by **Mobile (Kotlin)** to enforce separation between UI, presentation
logic, domain, and data access layers. This allows scalable and reactive UIs
while keeping state management predictable.

## Decomposition Structure

The **Run Path System** is composed of three main modules operating in a modular
and coordinated manner: **User Authentication**, **Routes**, and
**Notifications**. Each module performs a distinct role within the platform.

### Decomposition View

![Decomposition-View](./imgs/decomposition_view_prototype3.png)

### Modules and functionalities

#### User Authentication

Manages **user identity**, **access**, and **session control**and interacts
through internal APIs and events to maintain consistency and scalability. to
ensure secure authentication across the platform.

##### User Management

Handles the user account lifecycle:

- **Create user:** registers new users in the system.
- **Update user:** updates user profile information.
- **Delete user:** permanently removes a user account.
- **Change password:** allows users to update their password.

##### Session Management

Controls login and session state:

- **User login:** authenticates credentials and generates an access token.
- **Log out:** invalidates the active user session.
- **Verify token:** validates the authenticity and expiration of the access
  token.

#### Routes Service

Responsible for the **creation**, **management**, and **search** of running
routes.

##### Routes Management

Provides core CRUD functionality:

- **Create route:** allows users to define and save new running routes.
- **Update route:** edits existing route details.
- **Delete route:** removes a route from the system.

##### Routes Search

Enables discovery and exploration of routes:

- **Get routes:** retrieves a general list of available routes.
- **Filter nearby routes:** searches for routes near a specific geographic
  location.
- **Get route information:** provides detailed information about a selected
  route.

#### Notifications Service

Handles **email communications** triggered by user activity or engagement needs.

##### Email Notifications

Manages message composition and delivery:

- **Notify route completed:** sends a congratulatory email when a user completes
  a route.
- **Send engagement emails:** sends reactivation or motivational emails to
  inactive users.

# Quality attributes

## Security

### Scenario 1 – Unauthorized Interception and Network Link Compromise

- **Source:** Any malicious actor attempting to intercept or alter the
  communication between the web client and the system.
- **Stimulus:** Attempts to perform sniffing or man-in-the-middle attacks during
  information exchange with the web frontend.
- **Artifact:** Communication channel between the web client and the frontend
  component.
- **Enviroment:** Normal operation.
- **Response:** The system protects the exchanged information and verifies the
  authenticity of the communicating parties.
- **Response measure:** Intercepted data is unreadable and unusable, and any
  modification is detected and rejected.

<p align="center">
<img src="./imgs/scenario1_linkcompromise.png">
</p>

---

### Scenario 2 – Unauthorized Access to Private Components

- **Source:** Any malicious actor or automated scanner operating from the
  Internet.
- **Stimulus:** Attempts to directly communicate with sensitive system
  components (backend, orchestration, etc.).
- **Artifact:** Critical system components.
- **Enviroment:** Normal operation.
- **Response:** The system rejects direct requests to sensitive components and
  only allows access through authorized public entry points.
- **Response measure:** Unauthorized access attempts are rejected, and
  information about internal components remains concealed.

<p align="center">
<img src="./imgs/scenario2_unauthorizedaccess.png">
</p>

---

### Scenario 3 – Public Exposure of Critical Components

- **Source:** Internal or external attacker who has obtained initial access to a
  low-value public part of the system.
- **Stimulus:** The attacker attempts lateral movement to access other sensitive
  components (databases, services, etc.).
- **Artifact:** Critical system components.
- **Enviroment:** After compromise of a low-value public part of the system.
- **Response:** The system maintains access separation among components,
  preventing unauthorized access to internal resources.
- **Response measure:** Attempts to send network requests to other components
  are blocked, and the targeted resources remain inaccessible and protected.

<p align="center">
<img src="./imgs/scenario3_publicexposure.png">
</p>

---

### Scenario 4 – Service Degradation or Denial Due to Excessive Traffic

- **Source:** Attacker or automated bot attempting to degrade the system’s
  availability.
- **Stimulus:** Sending an excessive volume of requests to the frontend in order
  to saturate its processing capacity.
- **Artifact:** The runpath-web-frontend component and its public entry point.
- **Enviroment:** Normal operation under high request traffic.
- **Response:** The system detects abnormal behavior and blocks the source of
  the excessive requests.
- **Response measure:** Requests from the same IP address are blocked when
  exceeding a threshold of five requests per second.

<p align="center">
<img src="./imgs/scenario4_servicedegradation.png">
</p>

---

### Architectural tactics applied

#### 1. Encrypt Data

**Description:** This tactic aims to protect the confidentiality and integrity
of data in transit through end-to-end encryption, entity authentication, and
message integrity verification (e.g., TLS with certificates and MAC mechanisms).

**Application:** It is applied on the public channel between the web browser and
the runpath-web-frontend component, ensuring that all HTTP requests are
negotiated as HTTPS (TLS). Operational evidence includes valid digital
certificates on the frontend and TLS negotiation on public ports.

**Associated Pattern:** Secure Channel Pattern.

#### 2. Limit Access

**Description:** This tactic focuses on minimizing the attack surface and
controlling access to internal resources through intermediaries and filtering
policies, minimizing endpoint exposure, enforcing strict routing rules, hiding
metadata, and blocking unauthorized traffic before it reaches internal services.

**Application:** It is implemented at public entry points (the reverse proxies
serving the web and mobile frontends). These proxies enforce routing rules,
ACLs, and filters that only allow explicitly authorized traffic toward mapped
services, while hiding internal addresses and headers. It is also visible in
inter-subnet access rules that restrict which entities can invoke services
within backend_net and orchestration_net.

**Associated Pattern:** Reverse Proxy Pattern.

#### 3. Detect Service Denial

**Description:** This tactic aims to detect and mitigate service degradation
attempts by performing real-time traffic analysis (detecting bursts, suspicious
IPs, and anomalous request patterns) and applying automated countermeasures such
as rate limiting, connection throttling, temporary blocking, and
challenge-response mechanisms. The goal is to preserve availability for
legitimate users while filtering out malicious load.

**Application:** It is implemented in the WAF layer integrated into the inbound
proxy for the web frontend (load-balancer-web-proxy-waf), where request-rate
metrics and attack signatures are continuously monitored. Mitigation policies
are executed at this layer before traffic reaches runpath-web-frontend.

**Associated Pattern:** Web Application Firewall (WAF) Pattern.

---

### Architectural patterns applied

#### 1. Secure Channel Pattern

The RunPath System applies the Secure Channel Pattern. This is evidenced by the
connector provided for the web frontend, ensuring that all messages are
exchanged through the HTTPS protocol, which encrypts and validates all requests
and responses. The pattern protects user credentials and sensitive information
from potential attackers eavesdropping on the communication channel.

#### 2. Reverse Proxy Pattern

The RunPath System applies the Reverse Proxy Pattern. In the system, two reverse
proxies are implemented for the public endpoints (one for the web client and one
for the mobile client). These proxies mediate communication between the clients
and the system in a secure manner, redirecting requests to their corresponding
components and masking all internal infrastructure, including the API Gateway.
The pattern protects the system from attempts to scan or attack internal
services.

#### 3. Network Segmentation Pattern

The RunPath System applies the Network Segmentation Pattern. Each system tier is
isolated within a private network, allowing communication only between
components in adjacent network layers. This prevents access to private
components even if an attacker gains information about their locations. The
pattern prevents unauthorized entities from sending direct requests to backend
components, protecting them from direct attacks.

#### 4. Web Application Firewall (WAF) Pattern

The RunPath System applies the Web Application Firewall (WAF) Pattern. The
system integrates a WAF within the reverse proxy at the web client entry point,
establishing a boundary on incoming requests from the same IP address within a
given time interval, and displaying a locked window with a warning when the rule
is triggered. The pattern protects the web frontend component from potential
Denial of Service (DoS) attacks.

---

### Relationship Between Applied Patterns and Scenarios

| **Scenario**                                                        | **Pattern**                            | **Explanation**                                                                                                                                |
| ------------------------------------------------------------------- | -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Scenario 1 – Unauthorized Interception and Network Link Compromise  | Secure Channel Pattern                 | Ensures all communications between the client and the frontend are encrypted and authenticated, preserving data confidentiality and integrity. |
| Scenario 2 – Unauthorized Access to Private Components              | Reverse Proxy Pattern                  | Filters and controls all inbound traffic, exposing only authorized public endpoints while masking internal components and network structure.   |
| Scenario 3 – Public Exposure of Critical Components                 | Network Segmentation Pattern           | Separates the system into isolated network zones, preventing lateral movement and unauthorized access to sensitive backend services.           |
| Scenario 4 – Service Degradation or Denial Due to Excessive Traffic | Web Application Firewall (WAF) Pattern | Monitors and limits request rates, blocking suspicious or excessive traffic to maintain system availability against DoS attacks.               |

---

## Verification Tests

#### 1. Data Interception:

Using a packet capture tool (Wireshark), network traffic between the client and
the runpath-web-frontend component was intercepted. The captured packets show
that all transmitted information is encrypted, confirming that data in transit
is properly protected.

<p align="center">
<img src="./imgs/test_data_interception.jpeg">
</p>

#### 2. Ping Requests Between Containers:

Connectivity tests were performed among the deployed containers, recording both
successful and failed attempts. The results demonstrate that network
segmentation effectively isolates the data, services, and orchestration layers,
allowing access only between authorized components according to the private
network configuration.

<p align="center">
<img src="./imgs/test_pings.jpeg">
</p>

#### 3. DoS Attack Simulation:

An automated script executed 200 concurrent requests (in batches of 50) directed
to the runpath-web-frontend component, simulating a Denial of Service (DoS)
attack. The test results show that the system blocks access from the originating
source and displays a warning message, confirming that the configured WAF
defense mechanism was successfully triggered.

<p align="center">
<img src="./imgs/test_dos_simulation.png">
</p>
<p align="center">
<img src="./imgs/test_dos_simulation2.png">
</p>

---

## Performance and Scalability

### Performance testing analysis and results

A set of performance and stress tests were conducted using the **Jmeter** tool
to evaluate the system's behavior under various load conditions. The tests
focused on key performance indicators such as response time, throughput, and
error rates for critical endpoints and flows of the application.

For the tests, the software system was deployed locally in a single dedicated
node, and connected via LAN to another node that simulated multiple concurrent
users sending requests to the system through Jmeter.

#### Hardware specifications

The hardware specifications of the nodes used for testing were as follows:

**Hardware arrangement 1:**

- server node:
  - **CPU:** AMD Ryzen 5 4600H
  - **RAM:** 12 GB DDR4 3200 MHz
  - **Storage:** 250 GB SSD, 1TB HDD
  - **OS:** Windows 11 Home
- cliente node:
  - **CPU:** Intel Core i5-8250U
  - **RAM:** 8 GB DDR4 2400 MHz
  - **Storage:** 500 GB SSD
  - **OS:** Linux Mint 20.3

**Hardware arrangement 2:**

- server node:
  - **CPU:** AMD Ryzen 5 5600H
  - **RAM:** 8 GB DDR4 3600 MHz
  - **Storage:** 120 GB SSD
  - **OS:** Linux Ubuntu 20.04 LTS
- client node:
  - **CPU:** AMD Ryzen 5 3500U
  - **RAM:** 8 GB DDR4 3200 MHz
  - **Storage:** 512 GB SSD
  - **OS:** Windows 11 Home

The client connected to the server via a low traffic LAN network.

#### Test plan

A test plan was designed to simulate a normal user flow under varying load. The
results are as follows:

**Hardware arrangement 1:**

![performance curve 1](./imgs/performance/Performance%20Curve%201.png)

The system operates under optimal response times until reaching approximately
120 concurrent users in one second. Beyond this point, response times begin to
increase significantly. Therefore the knee in the performance curve is around
120 users/second. Around this workload, the system yields the following average
metrics, considering the destionation of requests:

- FRONT 38,33333333 ms
- AUTH 27876,75 ms
- FULL 10159 ms

While a single user request yields the following average metrics:

- FRONT 12 ms
- AUTH 480,75 ms
- FULL 186 ms

**Hardware arrangement 2:**

![performance curve 2](./imgs/performance/Performance%20curve%202.png)

The system operates under optimal response times until reaching approximately
100 concurrent users in one second. Beyond this point, response times begin to
increase significantly. Therefore the knee in the performance curve is around
100 users/second. Around this workload, the system yields the following average
metrics, considering the destionation of requests:

- FRONT 23,30769231 ms
- AUTH 20559,5 ms
- FULL 5364,05 ms

While a single user request yields the following average metrics:

- FRONT 4,692307692 ms
- AUTH 470,5 ms
- FULL 99,3 ms

---

### Performance scenarios in prototype 4

#### Full Flow Test in GCP

The following hardware specifications were used for testing:
**GCP infrastructure arrangement:**
The system was deployed on Google Cloud Platform (GCP) using two E2 nodes, each with 4 CPUs and 4GB of RAM.

**Cliente node:**
  - **CPU:** Intel Core i5-8250U
  - **RAM:** 8 GB DDR4 2400 MHz
  - **Storage:** 500 GB SSD
  - **OS:** Linux Mint 20.3

![full flow](./imgs/full%20flow%20.png)

This load test executed the complete application flow deployed on GCP,
including:

- User login
- Route search
- Route completion
- User data updates

However, the test stopped prematurely because Firebase has a write quota limit.
Upon reaching this limit, the system began generating errors, preventing the
completion of the performance test with the full planned load.

Under these conditions, the performance knee was located bellow 300 concurrent users (1 second), with the following average metrics:
- avg response time: 3454 ms
- throughput: 6187,6 requests/second 

To compare, with a 10 user load, the system yielded the following average metrics:
- avg response time: 937 ms
- throughput: 7,35 requests/second

#### No Update Flow Test in GCP

![no update flow](./imgs/no%20update.png)

For this test, the user data update process was omitted, thus avoiding
Firebase's write limit. By reducing the number of database write operations, the
following was achieved:

- Complete the performance test without premature errors
- Reach a higher number of concurrent users
- Obtain more representative performance metrics of the system under sustained
  load
- Demonstrate that the system can handle a higher volume of traffic when not
  limited by Firebase quotas

Under these conditions, the performance knee was located bellow 600 concurrent users (1 second), with the following average metrics:
- avg response time: 4980 ms
- throughput: 10057,6 requests/second 

To compare, with a 10 user load, the system yielded the following average metrics:
- avg response time: 188 ms
- throughput: 3,631 requests/second

---

### Scenario 1 – Authentication Service Performance

- **Source:** 110 legitimate users attempting to access the system.
- **Stimulus:** 440 requests are sent within one second.
- **Artifact:** The runpath-login component.
- **Enviroment:** Normal operation under high request traffic.
- **Response:** The system processes all authentication requests successfully.
- **Response measure:** All authentication requests are processed in response
  time less than 20559 miliseconds.

<p align="center">
<img src="./imgs/scenario1_authenticationperformance.png">
</p>

**Note:** The time mentioned in the response measure refers to the system’s
current processing time for those requests; therefore, the scenario aims to
reduce that response time.

---

### Scenario 2 - Frontend Performance

- **Source:** 100 legitimate users attempting to access the system.
- **Stimulus:** 1300 requests are sent within one second.
- **Artifact:** The runpath-web-frontend component.
- **Enviroment:** Normal operation under high request traffic.
- **Response:** The system processes all incoming access requests to the
  frontend.
- **Response measure:** All frontend requests are processed in response time
  less than 23 miliseconds.

<p align="center">
<img src="./imgs/scenario2_frontendperformance.png">
</p>

**Note:** The time mentioned in the response measure refers to the system’s
current processing time for those requests; therefore, the scenario aims to
reduce that response time.

---

### Architectural tactics applied

#### 1. Maintain Multiple Copies of Computations

**Description:** This tactic aims to improve system performance through
horizontal scaling, creating identical copies of the same node to distribute
processing load and reduce average response time. **Application:** It is applied
in the deployment of containers, where multiple instances of the
runpath-web-frontend and runpath-login components are executed. This allows
requests to be distributed among replicas of each service, optimizing overall
performance.  
**Associated Pattern:** Load Balancer Pattern, Service Replication Pattern.

---

### Architectural patterns applied

#### 1. Load Balancer Pattern

The RunPath System applies the Load Balancer Pattern. In the system, the
component that serves as both reverse proxy and WAF for runpath-web-frontend
also integrates load balancing functionality, determining which instance should
receive incoming requests based on its current capacity. Similarly, a dedicated
load balancer component is implemented for runpath-login, receiving requests
from the API Gateway and distributing them across available instances according
to their workload. This pattern ensures efficient horizontal scalability,
enhancing response time and performance of the associated components.

#### 2. Service Replication Pattern

The RunPath System applies the Service Replication Pattern.  
This pattern involves deploying multiple identical instances of key services or
components, allowing requests to be processed in parallel and reducing the load
on individual nodes.  
In the system, both _runpath-web-frontend_ and _runpath-login_ are replicated
into several instances, enabling the load balancers to distribute requests
dynamically.  
This replication increases the system’s throughput, fault tolerance, and overall
performance under high-demand conditions.

---

### Relationship Between Applied Patterns and Scenarios

| **Scenario**                                    | **Pattern**           | **Explanation**                                                                                                                                                                                  |
| ----------------------------------------------- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Scenario 1 – Frontend Performance               | Load Balancer Pattern | The load balancer distributes incoming user requests among multiple instances of the _runpath-web-frontend_ component, reducing response time and avoiding overload on a single node.            |
| Scenario 2 – Authentication Service Performance | Load Balancer Pattern | The load balancer distributes authentication requests from the API Gateway across several _runpath-login_ instances, improving throughput and ensuring consistent performance under high demand. |

---

## Reliability

Reliability (high availability, resilience or fault tolerance) scenarios.

### Scenario 1 – Replication Pattern (Hot Spare in the Authentication Service)

![scenario 1 - replication pattern (hot spare in the authentication service)](./imgs/reliability/ESCENARIO_RELIABILITY_1.png)

- **Source:** Authentication service.
- **Stimulus:** Failure of one authentication service pod.
- **Artifact:** Authentication service pods deployed with replicas in
  Kubernetes.
- **Environment:** Normal system operation on GCP.
- **Response:** Kubernetes automatically redirects requests to the active
  replica of the authentication service.
- **Response measure:** The service remains available with no perceptible
  interruption for users.

---

### Scenario 2 – Service Discovery Pattern (Authentication Service Entry Point)

![scenario 2 - service discovery pattern (authentication service entry point)](./imgs/reliability/ESCENARIO_RELIABILITY_2.png)

- **Source:** Authentication service.
- **Stimulus:** Incoming authentication request while one pod is unavailable.
- **Artifact:** Kubernetes Service exposing the authentication service.
- **Environment:** Normal system operation.
- **Response:** The service discovery mechanism redirects the request to an
  available pod.
- **Response measure:** Authentication is completed successfully without the
  client knowing which pod handled the request.

---

### Scenario 3 – Cluster Pattern (Stateful Replicas in the Message Queue)

![scenario 3 - cluster pattern (stateful replicas in the message queue)](./imgs/reliability/ESCENARIO_RELIABILITY_3.png)

- **Source:** Message queue system.
- **Stimulus:** Failure of one stateful pod of the message queue.
- **Artifact:** StatefulSet of the message queue deployed in Kubernetes.
- **Environment:** Normal system operation under load.
- **Response:** The cluster keeps the messaging service available using the
  remaining active replicas.
- **Response measure:** No data is lost and messages continue to be processed
  correctly.

---

### Scenario 4 – Replication Pattern in the Frontend

![scenario 4 - replication pattern in the frontend](./imgs/reliability/ESCENARIO_RELIABILITY_4.png)

- **Source:** Frontend component.
- **Stimulus:** Failure of a frontend pod or saturation due to high traffic.
- **Artifact:** Replicas of the runpath-web-frontend deployed in Kubernetes.
- **Environment:** Normal operation under high demand.
- **Response:** Kubernetes automatically redirects traffic to the available
  frontend pods.
- **Response measure:** Users continue accessing the system without service
  interruption.

---

### Applied architectural tactics

#### 1. Redundant Spare

**Description:** This tactic aims to improve system reliability and availability
by maintaining spare instances of critical components that are ready to take
over when the primary instance fails. The redundant spare can be implemented as
a hot spare (fully updated and ready immediately), warm spare (periodically
updated), or cold spare (activated on failure). This ensures continuous service
availability by providing automatic failover capabilities.

**Application:** It is applied in Scenario 1 (Authentication Service) and
Scenario 4 (Frontend) through the deployment of multiple replicas of the
authentication service (`runpath-login`) and the frontend service
(`runpath-web-frontend`). These replicas act as hot spares, running
simultaneously and ready to handle requests immediately when a pod fails.
Kubernetes manages these replicas and automatically routes traffic to healthy
instances when failures occur, ensuring no perceptible interruption for users.

**Associated Pattern:** Service Replication Pattern, Hot Spare Pattern.

#### 2. Recovery from Faults — Preparations and Repair

**Description:** This tactic focuses on preparing the system for fault recovery
by establishing mechanisms that enable rapid detection and automatic repair of
faults. It involves maintaining readiness for recovery through health
monitoring, service discovery mechanisms, and automatic routing capabilities
that allow the system to seamlessly redirect requests to available resources
when faults are detected.

**Application:** It is applied in Scenario 2 (Service Discovery Pattern) through
Kubernetes Service discovery mechanisms and health checks (liveness and
readiness probes). When an authentication service pod becomes unavailable, the
service discovery mechanism automatically detects the fault and redirects
incoming authentication requests to available pods. The system maintains service
availability without the client knowing which specific pod handled the request,
demonstrating seamless fault recovery.

**Associated Pattern:** Service Discovery Pattern.

#### 3. Stateful Replication

**Description:** This tactic ensures that stateful components maintain data
consistency and availability across multiple replicas. Unlike stateless
replication, stateful replication preserves the state of the component (such as
message queues, databases, or session data) across all replicas, ensuring that
no data is lost and operations continue correctly even when individual instances
fail.

**Application:** It is applied in Scenario 3 (Cluster Pattern in Message Queue)
through the deployment of RabbitMQ as a StatefulSet with multiple replicas. The
message queue maintains its state (messages, queues, exchanges) across replicas,
ensuring that when one stateful pod fails, the cluster continues to process
messages correctly using the remaining active replicas. This prevents data loss
and ensures continuous message processing.

**Associated Pattern:** Cluster Pattern.

#### 4. Redundant Spare

**Description:** This tactic maintains spare instances of components that are
ready to take over when failures occur. By keeping redundant spares running and
synchronized, the system can automatically failover to healthy instances,
maintaining service availability without interruption.

**Application:** It is applied in Scenario 4 (Frontend Replication) through the
deployment of multiple replicas of the `runpath-web-frontend` component. These
replicas act as redundant spares, allowing Kubernetes to automatically redirect
traffic to available frontend pods when a pod fails or becomes saturated due to
high traffic. This ensures users continue accessing the system without service
interruption.

**Associated Pattern:** Service Replication Pattern, Hot Spare Pattern.

---

### Applied architectural patterns

#### 1. Service Replication Pattern

The RunPath System applies the Service Replication Pattern.

This pattern involves deploying multiple identical instances of key services or
components, allowing requests to be processed in parallel and providing fault
tolerance through redundancy.

In the system, both `runpath-web-frontend` and `runpath-login` are replicated
into several instances, enabling automatic failover when individual pods fail.
Kubernetes manages these replicas and automatically redirects traffic to healthy
instances, ensuring continuous service availability.

This replication increases the system's fault tolerance, resilience, and overall
reliability under failure conditions.

#### 2. Hot Spare Pattern

The RunPath System applies the Hot Spare Pattern.

This pattern maintains standby instances of critical services that are ready to
take over immediately when the primary instance fails. In the system, multiple
replicas of the authentication service are kept running simultaneously, with
Kubernetes automatically routing requests to available instances when failures
occur.

The pattern ensures that authentication services remain available with no
perceptible interruption for users, even when individual pods fail.

#### 3. Service Discovery Pattern

The RunPath System applies the Service Discovery Pattern.

This pattern enables automatic detection and routing to available service
instances without requiring clients to know the specific location of each
instance. Kubernetes Services act as service discovery mechanisms, maintaining a
stable endpoint that automatically routes requests to healthy pods.

In the system, the Kubernetes Service for the authentication service abstracts
the underlying pod instances, allowing requests to be automatically redirected
to available pods when one becomes unavailable. This ensures that authentication
requests are completed successfully without the client knowing which specific
pod handled the request.

#### 4. Cluster Pattern

The RunPath System applies the Cluster Pattern.

This pattern involves grouping multiple instances of a service into a cluster
that works together to provide high availability and fault tolerance. The
cluster maintains service availability even when individual instances fail.

In the system, the message queue (RabbitMQ) is deployed as a StatefulSet
cluster, ensuring that messaging services remain available using the remaining
active replicas when one pod fails. The pattern ensures that no data is lost and
messages continue to be processed correctly.

## Interoperability

Interoperability scenario.

### Scenario 5 – Interoperability Scenario (Authentication Data Shared Across Services)

![interoperability scenario](./imgs/interoperability/ESCENARIO_INTEROPERABILITY.drawio.png)

- **Source:** Authentication service.
- **Stimulus:** Credential validation request from another service.
- **Artifact:** Authentication tokens or credentials shared across services.
- **Environment:** Normal operation of the distributed system.
- **Response:** The system validates the token and allows interoperable access
  between services.
- **Response measure:** Only properly authenticated services and users can
  access protected resources.

---

### Applied architectural tactics

#### 1. Standardize Interfaces

**Description:** This tactic focuses on establishing common communication
protocols and data formats that enable different services to interact
seamlessly. By standardizing interfaces, services can exchange information and
coordinate operations effectively.

**Application:** The system uses standardized authentication tokens (JWT tokens)
and REST/GraphQL APIs for inter-service communication. The API Gateway provides
a unified interface for authentication and authorization, allowing all services
to validate tokens using consistent mechanisms.

**Associated Pattern:** API Gateway Pattern, Token-Based Authentication Pattern.

#### 2. Coordinate Shared Resources

**Description:** This tactic involves managing shared resources, such as
authentication data and user credentials, in a way that allows multiple services
to access and validate them consistently.

**Application:** The authentication service (`runpath-login`) acts as the
central authority for user authentication and token validation. Other services
communicate with the authentication service through the API Gateway to validate
tokens and verify user credentials, ensuring consistent authentication across
all services.

**Associated Pattern:** API Gateway Pattern, Centralized Authentication Pattern.

#### 3. Manage Dependencies

**Description:** This tactic focuses on managing dependencies between services
to ensure that they can interoperate effectively while maintaining loose
coupling and independence.

**Application:** Services depend on the authentication service for token
validation, but this dependency is managed through the API Gateway, which
provides a stable interface and handles authentication coordination. Services
can operate independently while still maintaining secure, interoperable access
to shared authentication resources.

**Associated Pattern:** API Gateway Pattern, Service-Oriented Architecture
Pattern.

---

### Applied architectural patterns

#### 1. API Gateway Pattern

The RunPath System applies the API Gateway Pattern.

This pattern provides a single entry point for all service interactions,
centralizing cross-cutting concerns such as authentication, authorization, and
request routing.

In the system, the API Gateway orchestrates authentication requests and token
validation, allowing services to interoperate securely. When a service needs to
validate credentials or tokens, it communicates through the API Gateway, which
coordinates with the authentication service to provide consistent authentication
across all services.

The pattern enables interoperable access between services while maintaining
security and consistency.

#### 2. Token-Based Authentication Pattern

The RunPath System applies the Token-Based Authentication Pattern.

This pattern uses standardized tokens (such as JWT) to represent authenticated
sessions and user credentials, allowing tokens to be shared and validated across
multiple services.

In the system, authentication tokens are issued by the authentication service
and can be validated by any service through the API Gateway. This enables
interoperable access between services, as tokens serve as a standardized
mechanism for authentication that all services can understand and validate.

The pattern ensures that only properly authenticated services and users can
access protected resources across the distributed system.

#### 3. Centralized Authentication Pattern

The RunPath System applies the Centralized Authentication Pattern.

This pattern centralizes authentication logic in a single service, allowing
other services to delegate authentication and authorization decisions to this
central authority.

In the system, the authentication service (`runpath-login`) serves as the
central authentication authority. All services that need to validate credentials
or tokens communicate with the authentication service through the API Gateway,
ensuring consistent authentication policies and interoperable access across the
entire system.

The pattern ensures that authentication data is shared consistently across
services while maintaining security and reducing duplication of authentication
logic.

---