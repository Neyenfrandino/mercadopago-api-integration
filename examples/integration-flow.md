# Integration flow

Historical architecture summarized from the original payment repository and routes.

```mermaid
flowchart LR
    A[Client request] --> B[Request validation]
    B --> C[Payment preference adapter]
    C --> D[Payment provider SDK]
    D --> E[Preference response]
    F[Payment status request] --> G[Provider status adapter]
    G --> H[Payment provider API]
    H --> I[Status response]
```

The original project used FastAPI, Pydantic, the Mercado Pago SDK and HTTPX. This diagram documents the integration design, not a deployed service. Live payment requests, token handling, payment identifiers and unauthenticated status routes are deliberately excluded from this edition.
