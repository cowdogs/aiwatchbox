# Design: Watch Collection

## Summary
One Go backend service backed by PostgreSQL serves Dart and Flutter clients for the web UI and the mobile UI through a shared API. The Dart and Flutter clients call Go services. Business logic lives in the backend domain and service layer, with database constraints used where they protect invariants. A rule change is made once on the backend and is reflected in every UI that calls the API.

## Design goals
General design goals as of 2026-11-29. Not finalized; expect these to change as the design develops.

- The UI must be usable by a new collector who may not know watch collecting terminology. Use plain labels in the UI instead of terms like "execution" and "collection," and show the common statuses first (Owns, Wants, Sold), with the rest behind a further step.
- Search first. Users search by model number directly to the execution and inherit the catalog tree above it. The hierarchy is data plumbing, not navigation. Photo add lands on the execution the same way.
- After a model number, prompt for the attributes that distinguish one execution from another (dial color, case color, case material). Include a "none of these" path that creates a new execution when the catalog falls short.
- Attribute complexity stays on the backend. Attribute definitions and scoping will be complex; the user only sees simple prompts.
- Ownership and whereabouts are separate tracks. A user still owns a watch while it is at service or lent out, so those statuses overlap with Owns rather than replacing it. How to model the two tracks is still open.
- Caliber data sourcing is undecided. Options discussed: license or partner with Caliber Corner, use WatchBase or Ranfft DB, or build from manufacturer data. Licensing terms and scraping restrictions need a decision before any bulk import.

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
- A user is linked to an execution through a user-watch record: one record per physical watch. A user can own several watches of the same execution, each with its own record, its own purchase and sale details, and its own fate (keep one, sell the rest). Each record carries the serial number when known, or a user-given label so the user can tell identical watches apart.
- Status is a dated history on the user-watch record, not a single field. Each status record carries the relationship type (Owns, Owned, Wants, Grail, Incoming, For sale, Sold, Waitlisted, At service, Lent out, Borrowed, Gifted, Inherited, Lost, Stolen), a start date, and an end date. Statuses can repeat over time: a watch can be a grail, then owned, then sold, then a grail again. The current status is the record with no end date.
- Facts that do not change, such as serial number and purchase details, live on the user-watch record. Which fields are date-specific will be worked out with the attributes.

Watch attributes are stored separately from the core catalog rows. Attribute definitions have one of these scopes: global, brand, model, or user. The backend enforces attribute scope rules when values are written.

Entity relationships will be documented with an ERD in this section. A separate UML-style domain model document is skipped for now.

```mermaid
erDiagram
    COMPANY ||--o{ BRAND : owns
    BRAND ||--o{ COLLECTION : has
    COLLECTION ||--o{ MODEL : has
    MODEL ||--o{ EXECUTION : has
    CALIBER ||--o{ EXECUTION : "used by"
    USER ||--o{ USER_WATCH : has
    EXECUTION ||--o{ USER_WATCH : "linked by"
    USER_WATCH ||--o{ USER_WATCH_STATUS : has
    USER_WATCH {
        string label
        string serial_number
    }
    USER_WATCH_STATUS {
        string status
        date start_date
        date end_date
    }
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
