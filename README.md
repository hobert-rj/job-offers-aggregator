# Job Offers Aggregator

NestJS backend that fetches job offers from two external providers on a schedule, normalizes them into a single schema, stores them in PostgreSQL, and serves them through a filterable REST API.

## Features

- **Scheduled ingestion** — a cron job periodically fetches job offers from two external providers. The schedule is configurable with `JOB_FETCH_CRON` and defaults to every minute.
- **Normalization** — each provider has its own adapter and transformer that convert provider-specific payloads into a unified `JobOffer` entity.
- **PostgreSQL persistence** — stores job offers through TypeORM. A unique constraint on `(provider, originalJobId)` prevents duplicate entries.
- **REST API** — `GET /api/job-offers` with filtering (`title`, `location`, `salaryMin`, `salaryMax`) and pagination (`page`, `limit`).
- **Swagger UI** — interactive API documentation served at `/api-docs`.
- **Retries with exponential backoff** — database reads are wrapped in a retry helper (2 retries by default, starting at 1 second and doubling each attempt).
- **Tests** — unit tests colocated with the source files and e2e tests under `test/`.

## Tech stack

- NestJS 11, TypeScript 5.7, Node.js 20+
- PostgreSQL 17 with TypeORM 0.3 (`pg`)
- `@nestjs/schedule` for cron jobs, `@nestjs/axios` for HTTP calls
- `@nestjs/swagger`, `class-validator`, `class-transformer`
- Jest and Supertest for tests
- Docker Compose for local PostgreSQL

## Project structure

```text
src/
├── app.module.ts                    # Root module: config, TypeORM, scheduler, feature modules
├── main.ts                          # Application entry point (loads .env, starts Nest)
├── setup.ts                         # Swagger, global ValidationPipe, ClassSerializerInterceptor
├── scheduler/
│   └── fetch-job-offers.job.ts      # Cron job that starts ingestion
├── modules/
│   ├── api-integration/
│   │   ├── api-integration.module.ts
│   │   ├── api-integration/
│   │   │   └── api-integration.service.ts   # Fetches, transforms, and stores provider jobs
│   │   ├── adapters/
│   │   │   ├── api1.adapter.ts      # Provider 1 HTTP client
│   │   │   └── api2.adapter.ts      # Provider 2 HTTP client
│   │   └── transformers/
│   │       └── job-offer.transformer.ts     # Provider payloads → unified JobOffer shape
│   └── job-offers/
│       ├── job-offers.module.ts
│       ├── dto/
│       │   ├── job-offer.dto.ts     # Query params (JobOfferQueryDto)
│       │   ├── job-offer-output.dto.ts
│       │   └── job-offers-response.dto.ts
│       ├── entities/
│       │   └── job-offer.entity.ts
│       ├── job-offers/
│       │   ├── job-offers.controller.ts
│       │   └── job-offers.service.ts
│       └── repositories/
│           └── job-offers.repository.ts
└── shared/
    └── helpers/
        └── retry-with-exponential-backoff.ts
test/
├── integration/
│   ├── api-integration.e2e-spec.ts  # Transformation tests
│   └── job-offers.e2e-spec.ts       # API tests against PostgreSQL
├── jest-e2e.json
└── setup.ts                         # Loads .env.test
```

Unit tests (`*.spec.ts`) live next to the files they test.

## How it works

### 1. Scheduled ingestion

`FetchJobOffersJob` is scheduled with `@Cron(process.env.JOB_FETCH_CRON || CronExpression.EVERY_MINUTE)`. When it fires, it calls `ApiIntegrationService.processAllJobs()`, which runs both provider pipelines concurrently:

- **Provider 1:** `Api1Adapter.fetchJobs()` fetches jobs; `transformProvider1Job()` converts each job.
- **Provider 2:** `Api2Adapter.fetchJobs()` fetches jobs; `transformProvider2Job()` converts each entry in `data.jobsList`.

Each transformed offer is saved through the TypeORM repository. When a PostgreSQL unique violation (`23505`) occurs, the offer already exists and is skipped with a warning. Errors from one provider are caught and logged inside that provider's pipeline, so they do not stop the other provider.

Provider endpoints are currently defined in the adapters:

- Provider 1: `https://assignment.devotel.io/api/provider1/jobs`
- Provider 2: `https://assignment.devotel.io/api/provider2/jobs`

### 2. Transformation

| Field | Provider 1 | Provider 2 |
|---|---|---|
| `originalJobId` | `jobId` | key in `data.jobsList` |
| `title` | `title` | `position` |
| `location` | `details.location` | `location.city` + `, ` + `location.state` |
| `remote` | `null` (not provided) | `location.remote` |
| `jobType` | mapped from `details.type` | `null` (not provided) |
| `salaryMin` / `salaryMax` | parsed from `details.salaryRange` (e.g. `$57k - $127k` → `57000` / `127000`) | `compensation.min` / `compensation.max` |
| `currency` | `null` (not provided) | mapped from `compensation.currency` |
| `companyName` | `company.name` | `employer.companyName` |
| `companyIndustry` | `company.industry` | `null` (not provided) |
| `companyWebsite` | `null` (not provided) | `employer.website` |
| `skills` | `skills` | `requirements.technologies` |
| `postedDate` | `postedDate` | `datePosted` |

Unrecognized job types and currencies fall back to `Other` (`JobTypeEnum.OTHER`, `CurrencyEnum.OTHER`).

### 3. Reading job offers

`JobOffersController` delegates to `JobOffersService`, which wraps the repository query in `retryWithExponentialBackoff(fn, retries = 2, delay = 1000)`. If all attempts fail, the service throws `503 Service Unavailable`.

Results are serialized with `JobOfferOutputDto` (using `@Expose()` and a global `ClassSerializerInterceptor` with the `excludeAll` strategy), and global query validation is handled by `ValidationPipe` with `transform`, `whitelist`, and implicit conversion enabled.

## API

### `GET /api/job-offers`

Returns paginated job offers.

| Query parameter | Type | Required | Description |
|---|---|---|---|
| `title` | string | no | Case-insensitive substring match on `title` (`ILIKE`) |
| `location` | string | no | Case-insensitive substring match on `location` (`ILIKE`) |
| `salaryMin` | integer ≥ 0 | no | Returns offers whose `salaryMin` is greater than or equal to this value |
| `salaryMax` | integer ≥ 0 | no | Returns offers whose `salaryMax` is less than or equal to this value |
| `page` | integer ≥ 1 | no | Page number; defaults to `1` |
| `limit` | integer ≥ 1 | no | Items per page; defaults to `10` |

Example request:

```http
GET /api/job-offers?title=Engineer&page=1&limit=10
```

Example response:

```json
{
  "data": [
    {
      "id": "1",
      "provider": "provider1",
      "originalJobId": "P1-001",
      "title": "Software Engineer",
      "location": "New York, NY",
      "remote": null,
      "jobType": "Full-Time",
      "salaryMin": 70000,
      "salaryMax": 120000,
      "currency": null,
      "companyName": "TechCorp",
      "companyIndustry": "Technology",
      "companyWebsite": null,
      "skills": ["JavaScript", "Node.js"],
      "postedDate": "2025-02-10T05:25:50.190Z",
      "createdAt": "2025-02-10T05:25:50.190Z",
      "updatedAt": "2025-02-10T05:25:50.190Z"
    }
  ],
  "total": 1
}
```

Interactive docs: `http://localhost:3000/api-docs` (Swagger UI).

## Environment variables

Copy `.env.example` to `.env` and adjust the values:

| Variable | Description |
|---|---|
| `PORT` | HTTP port for the API. Defaults to `3000`. |
| `POSTGRES_HOST` | PostgreSQL host (e.g. `localhost`). |
| `POSTGRES_PORT` | PostgreSQL port (e.g. `5432` for the development database). |
| `POSTGRES_USER` | PostgreSQL user. |
| `POSTGRES_PASSWORD` | PostgreSQL password. |
| `POSTGRES_DB` | PostgreSQL database name. |
| `TYPEORM_SYNCHRONIZE` | Set to `true` to let TypeORM create/update tables from entities. |
| `JOB_FETCH_CRON` | Cron expression for the fetch job. When empty or unset, the job runs every minute (`* * * * *`). |

## Getting started

### Prerequisites

- Node.js 20 or later and npm
- Docker with Docker Compose (for the provided PostgreSQL services), or a local PostgreSQL instance

### Setup

1. **Create the environment file:**

   ```bash
   cp .env.example .env
   ```

   Update database credentials in `.env` if needed.

2. **Start PostgreSQL:**

   ```bash
   docker compose up -d
   ```

   This starts the `my-job-offers-app-db` service (`postgres:17`) on host port `5432` with a named volume (`postgres_data`). The Compose file reads `POSTGRES_USER`, `POSTGRES_PASSWORD`, and `POSTGRES_DB` from `.env`.

3. **Install dependencies and start the app:**

   ```bash
   npm install
   npm run start:dev
   ```

   The API is available at `http://localhost:3000` by default, and Swagger UI at `http://localhost:3000/api-docs`.

### Production build

```bash
npm run build
npm run start:prod
```

### Running the fetch job on a custom schedule

Set `JOB_FETCH_CRON` in `.env` (or in the process environment) before starting the app, for example:

```dotenv
JOB_FETCH_CRON=*/5 * * * *
```

## Testing

### Unit tests

```bash
npm test
```

Runs Jest tests matching `src/**/*.spec.ts`, covering adapters, the transformer, services, the controller, the repository, and the retry helper. Coverage can be generated with `npm run test:cov`.

### End-to-end tests

E2E tests live in `test/integration/` and load their configuration from `.env.test` (see `test/setup.ts`). `job-offers.e2e-spec.ts` connects to PostgreSQL, clears the `job_offers` table, and seeds test records, so use the dedicated test database:

```bash
cp .env.test.example .env.test
docker compose -f docker-compose-test.yml up -d
npm run test:e2e
```

`docker-compose-test.yml` starts `my-job-offers-app-test-db` (`postgres:17`) on host port `5433` with its own `postgres_data_test` volume and reads its credentials from `.env.test`. `.env.test.example` already sets `POSTGRES_PORT=5433` to match.

Stop a database service with `docker compose down` (or `docker compose -f docker-compose-test.yml down`; add `-v` to remove its volume).

## Scripts

| Command | Description |
|---|---|
| `npm run build` | Compile the NestJS app (`nest build`) |
| `npm run start` | Start the app (`nest start`) |
| `npm run start:dev` | Start in watch mode |
| `npm run start:debug` | Start in debug + watch mode |
| `npm run start:prod` | Run the compiled app (`node dist/main`) |
| `npm run lint` | Run ESLint with `--fix` |
| `npm run format` | Run Prettier on `src/**/*.ts` and `test/**/*.ts` |
| `npm test` | Run unit tests with Jest |
| `npm run test:watch` | Run unit tests in watch mode |
| `npm run test:cov` | Run unit tests with coverage |
| `npm run test:e2e` | Run e2e tests with `test/jest-e2e.json` |

## Notes

- This is a backend service only; there is no frontend UI. Swagger UI is available when the server is running.
- Provider URLs are currently hard-coded in `api1.adapter.ts` and `api2.adapter.ts`.
- The database schema is created through TypeORM synchronization (`TYPEORM_SYNCHRONIZE`); no migrations are included.
- `retryWithExponentialBackoff` is applied to the job-offer read path. Provider fetch errors are logged by the integration service.
