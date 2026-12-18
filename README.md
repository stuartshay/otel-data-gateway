# otel-data-gateway

[![Lint](https://github.com/stuartshay/otel-data-gateway/actions/workflows/lint.yml/badge.svg)](https://github.com/stuartshay/otel-data-gateway/actions/workflows/lint.yml)
[![Docker](https://github.com/stuartshay/otel-data-gateway/actions/workflows/docker.yml/badge.svg)](https://github.com/stuartshay/otel-data-gateway/actions/workflows/docker.yml)
[![Publish Types](https://github.com/stuartshay/otel-data-gateway/actions/workflows/publish-types.yml/badge.svg)](https://github.com/stuartshay/otel-data-gateway/actions/workflows/publish-types.yml)
[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-stuartshay%2Fotel--data--gateway-blue?logo=docker)](https://hub.docker.com/repository/docker/stuartshay/otel-data-gateway)
[![npm](https://img.shields.io/npm/v/@stuartshay/otel-graphql-types?logo=npm&label=otel-graphql-types)](https://www.npmjs.com/package/@stuartshay/otel-graphql-types)
[![Renovate](https://img.shields.io/badge/renovate-enabled-brightgreen?logo=renovatebot)](https://developer.mend.io/github/stuartshay/otel-data-gateway)
[![Node](https://img.shields.io/badge/Node.js-26-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-7.1-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

Apollo Server GraphQL BFF (Backend-for-Frontend) gateway that maps REST
endpoints from [otel-data-api](https://github.com/stuartshay/otel-data-api) to
a unified GraphQL API.

## Architecture

```mermaid
%%{init: {"theme": "neutral", "flowchart": {"curve": "linear"}}}%%
flowchart LR
    ui["otel-data-ui<br/>(React)"] --> gateway["otel-data-gateway<br/>(Apollo GraphQL BFF)"]
    gateway -->|REST| api["otel-data-api<br/>(FastAPI)"]
    api --> pool["PgBouncer<br/>:6432"]
    pool --> db["PostgreSQL<br/>+ PostGIS"]
```

## Quick Start

```bash
# With nvm, select Node.js 26 from .nvmrc for this shell
nvm install
nvm use

# Setup
./setup.sh

# Development (watch mode)
npm run dev

# Open GraphQL Playground
open http://localhost:4000
```

## GraphQL Queries

| Query                | REST Endpoint                      | Description         |
| -------------------- | ---------------------------------- | ------------------- |
| `locations`          | `/api/v1/locations`                | OwnTracks locations |
| `location`           | `/api/v1/locations/:id`            | Location by ID      |
| `devices`            | `/api/v1/locations/devices`        | List devices        |
| `locationCount`      | `/api/v1/locations/count`          | Location count      |
| `garminActivities`   | `/api/v1/garmin/activities`        | Garmin activities   |
| `garminActivity`     | `/api/v1/garmin/activities/:id`    | Activity by ID      |
| `garminTrackPoints`  | `/api/v1/garmin/.../tracks`        | Track points        |
| `garminSports`       | `/api/v1/garmin/sports`            | Sport types         |
| `garminChartData`    | `/api/v1/garmin/.../chart-data`    | Chart data points   |
| `garminActivityLaps` | `/api/v1/garmin/.../laps`          | Activity laps       |
| `unifiedGps`         | `/api/v1/gps/unified`              | Unified GPS points  |
| `dailySummary`       | `/api/v1/gps/daily-summary`        | Daily summary       |
| `referenceLocations` | `/api/v1/reference-locations`      | Reference locations |
| `referenceLocation`  | `/api/v1/reference-locations/:id`  | Reference by ID     |
| `nearbyPoints`       | `/api/v1/spatial/nearby`           | Nearby GPS points   |
| `calculateDistance`  | `/api/v1/spatial/distance`         | Calculate distance  |
| `withinReference`    | `/api/v1/spatial/within-ref/:name` | Within reference    |

## GraphQL Mutations

| Mutation            | REST Endpoint         | Description                        |
| ------------------- | --------------------- | ---------------------------------- |
| `triggerGarminSync` | `/api/v1/garmin/sync` | Trigger on-demand Garmin data sync |

## Example Query

```graphql
query {
  locations(device_id: "iphone", limit: 5) {
    items {
      id
      latitude
      longitude
      timestamp
      battery
    }
    total
    limit
    offset
  }
}
```

## Example Mutation

```graphql
mutation TriggerGarminSync($window_hours: Int, $lookback: Int) {
  triggerGarminSync(window_hours: $window_hours, lookback: $lookback) {
    status
    message
    accepted
    triggered_at
    started_at
    window_hours
    window_start
    lookback
  }
}
```

```json
{
  "window_hours": 48
}
```

```json
{
  "data": {
    "triggerGarminSync": {
      "status": "accepted",
      "message": "Sync started",
      "accepted": true,
      "triggered_at": "2026-03-12T01:25:14.586353+00:00",
      "started_at": null,
      "window_hours": 48,
      "window_start": null,
      "lookback": null
    }
  }
}
```

```json
{
  "data": {
    "triggerGarminSync": {
      "status": "conflict",
      "message": "Sync already in progress",
      "accepted": false,
      "triggered_at": null,
      "started_at": "2026-03-12T01:24:58.102924+00:00",
      "window_hours": null,
      "window_start": null,
      "lookback": null
    }
  }
}
```

## Environment Variables

| Variable             | Default                                 | Description              |
| -------------------- | --------------------------------------- | ------------------------ |
| `PORT`               | `4000`                                  | Server port              |
| `OTEL_DATA_API_URL`  | `https://api.lab.informationcart.com`   | API URL                  |
| `NODE_ENV`           | `production`                            | Environment              |
| `SONAR_HOST_URL`     | `https://sonar.lab.informationcart.com` | SonarQube URL            |
| `SONAR_PROJECT_KEY`  | `otel-data-gateway`                     | SonarQube project key    |
| `SONAR_PROJECT_NAME` | `otel-data-gateway`                     | SonarQube project name   |
| `SONAR_TOKEN`        |                                         | SonarQube analysis token |

## Commands

```bash
make help          # Show all commands
make dev           # Start dev server (watch mode)
make build         # Build for production
make start         # Start production server
make lint          # Run all linters
make format        # Format code
make type-check    # TypeScript type checking
make test          # Run tests
make sonar         # Coverage + SonarQube analysis
make docker-build  # Build Docker image
```

`make sonar` loads `.env` and `.env.local`, requires `SONAR_TOKEN`, generates
Jest coverage, and runs the local `@sonar/scan` CLI against
`https://sonar.lab.informationcart.com`.

## Docker

```bash
docker build -t stuartshay/otel-data-gateway .
docker run -p 4000:4000 \
  -e OTEL_DATA_API_URL=https://api.lab.informationcart.com \
  stuartshay/otel-data-gateway
```

## Target Infrastructure

| Property     | Value                           |
| ------------ | ------------------------------- |
| K8s Cluster  | k8s-pi5-cluster                 |
| Namespace    | otel-data-gateway               |
| DNS          | gateway.lab.informationcart.com |
| Docker Image | stuartshay/otel-data-gateway    |
| Port         | 4000                            |

## Related Repositories

- [otel-data-api](https://github.com/stuartshay/otel-data-api) — REST API backend
- [otel-ui](https://github.com/stuartshay/otel-ui) — React frontend
- [k8s-gitops](https://github.com/stuartshay/k8s-gitops) — Kubernetes deployment
