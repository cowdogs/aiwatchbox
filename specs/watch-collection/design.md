# Design: Watch Collection

## Summary
One Go backend service backed by PostgreSQL serves both the web UI and the mobile UI through a shared API. Business logic lives in the backend domain and service layer, with database constraints used where they protect invariants. A rule change is made once on the backend and is reflected in every UI that calls the API.

## Stack
- Backend: Go.
- Database: PostgreSQL.
- Clients: Web UI and mobile UI, both using the same backend API.
- TODO: Choose the web framework, mobile framework, API style, API versioning approach, and authentication approach.

## Data model
Core catalog hierarchy: Company -> Brand -> Model -> Execution.

Watch attributes are stored separately from the core catalog rows. Attribute definitions have one of these scopes: global, brand, model, or user. The backend enforces attribute scope rules when values are written.

TODO: Finalize tables, relationships, constraints, indexes, and migrations.

## API or interface contracts
The backend API is the shared contract for web and mobile clients.

Clients should stay thin. They may handle presentation, input formatting, local caching, and platform-specific behavior. They should not duplicate business rules such as validation, authorization, workflow state changes, calculations, or attribute scope checks.

TODO: Choose REST with OpenAPI, GraphQL, or another API style. Define versioning, error format, pagination, authentication, and compatibility rules.

## Storage and external services
PostgreSQL is the system of record.

Watch photos are stored outside the database. The database stores photo URLs or object keys, not image blobs.

TODO: Choose object storage, backup approach, and any external services.

## Security and privacy
The backend enforces authentication and authorization for all clients. Client-side checks may improve user experience, but they are not the security boundary.

TODO: Choose identity provider or session model, token handling, password policy if applicable, and sensitive data rules.

## Testing strategy
Backend business rules are tested once in the Go service and domain layers. Client tests focus on rendering, navigation, form behavior, and API integration.

TODO: Define unit, integration, contract, and acceptance test commands.

## Risks and tradeoffs
- API changes must remain compatible with released mobile clients or be versioned.
- Offline mobile behavior needs a decision: read-only cache, queued writes, or online-only.
- Server-side business logic reduces duplication, but the API must return enough state and error detail for both web and mobile UIs to present clear feedback.
