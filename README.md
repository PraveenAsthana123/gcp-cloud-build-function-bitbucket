# gcp-cloud-build-bitbucket

> Sends build status of a commit from GCP Cloud Build to Bitbucket.

> Generated from the repository code on 2026-12-24. Facts only; items marked NOT DOCUMENTED / NOT RUN were not found or not executed.

## At a glance

| Item | Status |
|---|---|
| Pages found | 0 |
| API routes found | 0 |
| Database | none detected |
| Local AI (Ollama) referenced in code | no |
| Tests present | NO TESTS FOUND |
| CI workflow | no |
| Dockerfile | no |
| Lockfile | yes |
| Install + build (this audit) | INSTALL OK, no build script |
| Tailwind in dependencies | no |

## Run it

```bash
npm ci
npm run test   # echo "Error: no test specified" && exit 1
```

Default URL: NOT DOCUMENTED (no -p in scripts)

## Configuration

Environment variable names read by the code (copy `.env.example`, fill values yourself; never commit secrets):

- `BITBUCKET_TOKEN`

## Pages


## API routes

None found.

## Technology stack

- **@google-cloud/pubsub** ^0.18.0: NOT DOCUMENTED
- **axios** 0.19.0: NOT DOCUMENTED

Full table with runtime, CI and schema: [docs/TECH_STACK.md](docs/TECH_STACK.md).

## Architecture

Context and container views: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). Role views (solution, enterprise, security, GRC, strategy): [docs/architecture/](docs/architecture/).

### Request flow

```mermaid
flowchart LR
  B[Browser] --> P[Next.js page] --> R[API route]
```

More: [docs/FLOWCHARTS.md](docs/FLOWCHARTS.md) and [docs/SEQUENCE_DIAGRAMS.md](docs/SEQUENCE_DIAGRAMS.md).

## Known gaps

- No tests found.
- No CI workflow.
- Security review, load test and accessibility audit: NOT RUN.

## License

Private repository. No licence granted.
