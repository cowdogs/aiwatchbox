# Design: Watch Collection

## Summary
One Go backend service backed by PostgreSQL serves Dart and Flutter clients for the web UI and the mobile UI through a shared API. The Dart and Flutter clients call Go services. Business logic lives in the backend domain and service layer, with database constraints used where they protect invariants. A rule change is made once on the backend and is reflected in every UI that calls the API.

## Stack
- Backend: Go.
- Database: PostgreSQL.
- Clients: Dart and Flutter for the starting web and mobile user interfaces. Both call the same backend API.
- TODO: Choose the API style, API versioning approach, authentication approach, and Flutter state management, routing, and data packages.

## Data model
Core catalog hierarchy: Company/Group -> Brand -> Collection -> Model -> Execution.

- A company or group (for example Swatch Group, Rolex Group) owns one or more brands. Each brand keeps its own facts, such as founding date and address, which can differ from the owning company's facts.
- When the company and the brand are the same, keep both records. The company record holds corporate facts and the brand record holds brand facts, so no fact is duplicated.
- A brand has collections (for example Rolex Submariner, Omega Seamaster). A collection is a named family of watches sharing a design and purpose.
- A collection has models, and a model has executions. An execution is a specific reference or variant: dial, bezel, material, size.
- Caliber sits below execution. Each execution uses exactly one caliber, so Execution -> Caliber is many-to-one. One caliber can be used by executions across many models and brands. The many-to-many relationship between Model and Caliber is inferred through executions, not stored.

Watch attributes are stored separately from the core catalog rows. Attribute definitions have one of these scopes: global, brand, model, or user. The backend enforces attribute scope rules when values are written.

Entity relationships will be documented with an ERD in this section. A separate UML-style domain model document is skipped for now.

```mermaid
erDiagram
    COMPANY ||--o{ BRAND : owns
    BRAND ||--o{ COLLECTION : has
    COLLECTION ||--o{ MODEL : has
    MODEL ||--o{ EXECUTION : has
    CALIBER ||--o{ EXECUTION : "used by"
```

TODO: Finalize tables, relationships, constraints, indexes, and migrations.

## API or interface contracts
The backend API is the shared contract for web and mobile clients.

Dart and Flutter clients should stay thin. They may handle presentation, navigation, form state, input formatting, local caching, optimistic updates, and platform-specific behavior. They should not own authoritative business rules such as validation, authorization, workflow state changes, calculations, or attribute scope checks. Simple client-side checks may improve user experience, but the Go backend revalidates and remains the source of truth.

TODO: Choose REST with OpenAPI, GraphQL, or another API style. Define versioning, error format, pagination, authentication, and compatibility rules.

## Storage and external services
PostgreSQL is the system of record.

Watch photos are stored outside the database. The database stores photo URLs or object keys, not image blobs.

TODO: Choose object storage, backup approach, and any external services.

## Security and privacy
The backend enforces authentication and authorization for all clients. Client-side checks may improve user experience, but they are not the security boundary.

TODO: Choose identity provider or session model, token handling, password policy if applicable, and sensitive data rules.

## Testing strategy
Backend business rules are tested once in the Go service and domain layers. Flutter tests focus on widgets, navigation, form behavior, and API integration.

TODO: Define unit, integration, contract, and acceptance test commands.

## Risks and tradeoffs
- API changes must remain compatible with released mobile clients or be versioned.
- Offline mobile behavior needs a decision: read-only cache, queued writes, or online-only.
- Server-side business logic reduces duplication, but the API must return enough state and error detail for both web and mobile UIs to present clear feedback.
- Flutter Web should be evaluated for SEO, accessibility, text selection, and initial load behavior. If the web UI later needs a separate framework, it should keep using the same Go API.
