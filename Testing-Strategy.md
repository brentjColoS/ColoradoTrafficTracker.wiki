# Testing Strategy

This project uses a layered testing strategy so regressions are caught early and quality checks are objective.

Today, the automated baseline is strongest in unit/regression coverage plus focused Spring integration tests. Dedicated end-to-end Failsafe-style API flows are still a next-step area rather than a current strength.

## Strategy at a glance

| Layer | Goal | Current examples |
|---|---|---|
| Unit tests | Validate isolated logic quickly | Filter behavior, property parsing, mapper correctness, geometry/math helpers |
| Regression tests | Lock in behavior for known edge cases | Forecast stability and anomaly variance handling tests in `api-service` |
| Spring context tests | Verify wiring/config still boots | `RoutesApplicationTest`, `IngestApplicationTests`, security/rate-limit integration tests |
| Mutation testing | Measure test effectiveness, not just line execution | PIT profile across `routes-service`, `ingest-service`, and `api-service` |

## Quality gates

### Coverage gate (JaCoCo)

- Enforced in `verify` phase.
- Bundle minimums:
  - Line coverage: `30%`
  - Branch coverage: `15%`

These are baseline guardrails to prevent major coverage regressions while the suite continues to grow.

### Mutation gate (PIT)

- Enabled with profile: `-Pmutation`
- CI runs mutation testing for:
  - `routes-service`
  - `ingest-service`
  - `api-service`
- Mutation thresholds:
  - `routes-service`: `70%`
  - `ingest-service`: `35%` (currently scoped to heavily tested classes)
  - `api-service`: `60%`

## Commands

Run standard verification:

```bash
./mvnw clean verify
```

Run mutation testing:

```bash
./mvnw -Pmutation -pl routes-service,ingest-service,api-service -am test
```

PowerShell:

```powershell
.\mvnw.cmd clean verify
.\mvnw.cmd -Pmutation -pl routes-service,ingest-service,api-service -am test
```

## PR quality workflow

For larger changes, use small PR slices:

1. `test/foundation-*` for new tests and safety gates.
2. `test/mutation-*` for PIT scope/threshold updates.
3. `docs/testing-*` for README/wiki updates.

Before opening each PR:

1. Run local verification (`clean verify`).
2. Capture what changed and why.
3. Add a short self-review:
   - What could regress?
   - What is still weak?
   - What should be tested next?

This keeps code quality decisions explicit and review-friendly.
