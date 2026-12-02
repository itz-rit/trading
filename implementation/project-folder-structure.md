# Proposed project folder structure

```text
platform/
  apps/
    web/                         # Public web client
    mobile/                      # Optional React Native client
    api/                         # HTTP API / BFF
    worker/                      # Durable workflow and reconciliation jobs
  packages/
    contracts/                   # OpenAPI schemas, shared DTOs, error codes
    domain/                      # Value objects, state machine, fee calculations
    ui/                          # Accessible shared components
    config/                      # Typed non-secret configuration
    observability/               # Logging, metrics, tracing helpers
  services/
    identity/
    catalog/
    quotes/
    transactions/
    payments/
    kyc/
    blockchain/
    partners/
    notifications/
    audit/
  adapters/
    payments/
    kyc/
    pricing/
    chains/
    notifications/
  database/
    migrations/
    seeds/                       # Synthetic/sandbox fixtures only
  infra/
    environments/
    terraform/
    dashboards/
    runbooks/
  docs/
    architecture/
    api/
    compliance/
  tests/
    contract/
    integration/
    e2e/
```

Start with `apps/api`, `apps/worker`, `packages/domain`, and `services/*` as modules in one deployable backend if the team is small. Preserve module boundaries, idempotent interfaces and separate job processes from the beginning. Do not include production secrets or real identity/payment data in seeds or fixtures.
