# JobPlacementService

A microservices-based job placement platform used for the university final project (group 25). This repository contains multiple Kotlin/Gradle backend services, a React + Vite frontend, and observability configs.

**Repository Layout**
- **analytics/**: Analytics service (Kotlin, Gradle, Dockerfile)
- **api_gateway/**: API gateway (Kotlin, Gradle, Dockerfile)
- **communication_manager/**: Communication service (Kotlin, Gradle, Dockerfile). Config: [communication_manager/src/main/resources/application.yml](communication_manager/src/main/resources/application.yml#L1-L200)
- **customer_relationship_management/**: CRM service (Kotlin, Gradle, Dockerfile)
- **document_store/**: Document storage service (Kotlin, Gradle, Dockerfile)
- **front_end/**: React + Vite frontend. Dev entry: `src/main.tsx`
- **monitoring/**: Grafana/Prometheus/Loki configs and docker-compose for local monitoring stack
- Root files:
  - `compose.yaml` — top-level compose used for orchestration
  - `kc1-realm.json` — Keycloak realm export
  - `package.json` — (root, may be used for workspace tasks)

**Quick Start (development)**
Prerequisites: Java 17+, Node.js (16+), Docker (if using compose).

Run frontend (dev):

- Linux / macOS
```
cd front_end
npm install
npm run dev
```
- Windows (PowerShell)
```
cd front_end
npm install
npm run dev
```

Run a backend service locally (example: communication_manager):

- Linux / macOS
```
cd communication_manager
./gradlew bootRun
```
- Windows (PowerShell)
```
cd communication_manager
gradlew.bat bootRun
```

Build Docker images and run via compose (root `compose.yaml`):
```
docker compose up --build
```

Or use the service-level Dockerfiles in each service folder.

**Configuration & Secrets**
- Services read most runtime config from `src/main/resources/application.yml` per service. Example: [communication_manager/src/main/resources/application.yml](communication_manager/src/main/resources/application.yml#L1-L200)
- Do NOT commit secrets. Use environment variables, CI secrets, or a secret manager. If a secret is accidentally committed, rotate the credential immediately and remove it from Git history before pushing.

**Handling Exposed Secrets**
If GitHub push-protection blocks a push because it detected secrets:
- Rotate the affected credentials immediately (e.g., revoke Google OAuth client/secret/refresh token).
- Remove secrets from the repo history (recommended tools: `git-filter-repo` or `bfg`).
- After cleaning history, force-push the cleaned repo and ensure `.gitignore` / config patterns prevent future commits.

**Useful locations**
- Frontend entry: [front_end/src/main.tsx](front_end/src/main.tsx#L1)
- Communication service config: [communication_manager/src/main/resources/application.yml](communication_manager/src/main/resources/application.yml#L1-L200)
- Monitoring configs: [monitoring/configs](monitoring/configs)

**Contributing / Notes**
- Coordinated history rewrite is disruptive: notify collaborators before force-pushing.
- Keep secrets out of commits; prefer environment-based configuration.

