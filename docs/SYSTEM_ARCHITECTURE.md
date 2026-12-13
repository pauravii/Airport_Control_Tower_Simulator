
# System Architecture

## Airport Control Tower Simulator - Web Edition

The application follows a layered architecture. The browser communicates with the Spring Boot web layer through JSON over HTTP. The web layer delegates operations to the simulation engine, which uses custom-built data structures and model classes.

## Architecture Diagram

```mermaid
flowchart TB
    A["Browser UI<br/>HTML, CSS, JavaScript, Canvas"]

    B["HTTP / JSON API"]

    subgraph WEB["Web Layer - Spring Boot"]
        C["Controllers"]
        D["SimulationService"]
        E["DTOs and ViewFactory"]
    end

    subgraph ENGINE["Simulation Engine"]
        F["Simulator and Scheduler"]
        G["Runway Manager"]
        H["Emergency Manager"]
        I["Route Service and Tracker"]
        J["Delay Predictor and Analytics"]
    end

    subgraph CORE["Core Layer"]
        K["Custom Data Structures<br/>Hash Table, Heap, Stack, Queues,<br/>Linked Lists, Trees and Graphs"]
        L["Model Classes<br/>Flight, Runway, Gate, Airport"]
    end

    A <-->|"JSON over HTTP"| B
    B <--> C
    C <--> D
    D <--> E
    D <--> F
    F <--> G
    F <--> H
    F <--> I
    F <--> J
    F <--> K
    F <--> L
    G <--> K
    H <--> K
    I <--> K
    J <--> K
```

## Layer Responsibilities

### 1. Browser Layer
- Displays the airport control-room interface.
- Shows radar, flight information, queues, routes and analytics.
- Sends user actions to the backend.

### 2. Web Layer
- Handles HTTP requests through Spring Boot controllers.
- Uses SimulationService to coordinate application operations.
- Converts application data into DTOs and JSON responses.

### 3. Engine Layer
- Runs the airport simulation.
- Manages flight scheduling and runway allocation.
- Handles emergencies, route planning, tracking and analytics.

### 4. Core Layer
- Contains custom-built data structures and algorithms.
- Stores flight, runway, gate and airport models.
- Keeps the core independent of Spring Boot and web code.

## Design Principle

Dependencies point downwards. The data structures and model packages do not depend on the web layer or Spring Boot.

## Technology Stack

- Java 17
- Spring Boot 3.5
- Maven
- JUnit 5
- HTML, CSS and JavaScript
