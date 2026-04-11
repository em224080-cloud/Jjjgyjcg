```mermaid
sequenceDiagram
    participant User
    participant Web App
    participant API
    participant Database

    User->>Web App: Request
    Web App->>API: Forward request
    API->>Database: Query
    Database-->>API: Return data
    API-->>Web App: Send response
    Web App-->>User: Display response
```