# ResumePilot

Review a résumé against a target role, check the passages behind each suggestion and track applications from saved roles to interviews and offers.

**[Live demo](https://resume-pilot-aryan.vercel.app)** · [Local setup](#run-locally) · [First review](docs/first-review.md) · [Review tests](tests/review-pipeline.test.mjs) · [API reference](#api-reference)

## Try a review

Upload a text-based PDF or DOCX up to 5 MB and choose a role and experience level. Use fictional details for a demo. The review sends extracted text to DeepSeek.

Open a finding and compare the quoted passage with the proposed edit. Change the target role, run another review and compare the two versions. In the job tracker, record interview rounds, contacts and follow-ups. The dashboard shows weekly progress and interview conversion.

## How a review works

```mermaid
flowchart LR
  A[Next.js upload] --> B[Private Supabase bucket]
  A --> C[Inngest worker]
  B -->|Read file| C
  C --> D[Parse text]
  D --> E[DeepSeek review]
  E --> F[Check excerpts]
  F --> G[(PostgreSQL)]
```

| Engineering question | Implementation |
| --- | --- |
| Can the applicant close the tab? | The [upload handler](app/api/resumes/upload/route.ts) queues work. The [worker](lib/inngest/functions/process-resume.ts) parses the document and runs the review independently. |
| Did the model quote the résumé accurately? | [Evidence checks](lib/ai/review-evidence.ts) normalize text and discard findings with unmatched excerpts. A matching quote still needs human judgment. |
| What if a save runs twice? | [Database writes](lib/db/resumes.ts) use the run ID to avoid duplicate history entries and commit the review and its status together. |

The worker retries failed steps up to three times. During a rerun, the previous review stays available. See [failure recovery and test scenarios](docs/review-quality.md) for the limits of retries and manual requeueing.

## Run locally

Use npm and Node.js 22 (22.12 or newer). Clone the repository and configure the environment before installing dependencies because the install step generates Prisma Client.

```sh
git clone https://github.com/Aryan-Dahiya-23/resume-pilot.git
cd resume-pilot
cp .env.example .env
```

Use the variable names in [the environment template](.env.example).

| Service | Local configuration |
| --- | --- |
| Clerk | Set the publishable and secret keys for a development instance. |
| PostgreSQL | Point `DATABASE_URL` and `DIRECT_URL` at the same fresh development database. |
| Supabase Storage | Set the project URL and service role key. Create a private `resumes` bucket or set `SUPABASE_STORAGE_BUCKET`. |
| Inngest | Set `INNGEST_DEV=1` for the local worker. |
| DeepSeek | Supply the API key and optionally override `DEEPSEEK_MODEL`. |

For a fresh development database, use the full [Prisma schema](prisma/schema.prisma). The checked-in initial migration covers only the user table.

```sh
npm ci
npx prisma db push
npm run dev
```

Run `npm run inngest:dev` in a second terminal. Open [ResumePilot](http://localhost:3000) and the [Inngest dashboard](http://localhost:8288). The [first review guide](docs/first-review.md) traces one upload through storage, parsing and evaluation.

## Development

| Command | Purpose |
| --- | --- |
| `npm test` | Exercise the review pipeline with mocked services |
| `npm run lint` | Check the source with ESLint |
| `npm run build` and `npm start` | Build and serve the production bundle |
| `npm run prisma:generate` | Regenerate Prisma Client |
| `npm run prisma:migrate:dev` | Create a migration during development |
| `npm run prisma:studio` | Inspect local records |

The Next.js App Router serves [pages and API routes](app). The React client uses [TanStack Query](lib/react-query) for server state. [Storage](lib/supabase-storage.ts), [parsing](lib/resume-parser.ts) and [model calls](lib/ai/review-resume.ts) are separate modules.

<details>
<summary>Database schema and review history</summary>

```mermaid
erDiagram
    USER ||--o{ RESUME : owns
    USER ||--o{ JOB : tracks
    RESUME ||--o| RESUME_PARSE : has
    RESUME ||--o| RESUME_REVIEW : has
    RESUME ||--o{ RESUME_REVIEW_HISTORY : contains

    USER {
        string id PK
        string clerkId UK
        string email UK
        string name
        datetime createdAt
    }

    RESUME {
        string id PK
        string userId FK
        string fileName
        string storageKey
        string mimeType
        int size
        string roleTarget
        string targetLevel
        enum status "UPLOADED | PARSING | REVIEWING | READY | FAILED"
        datetime createdAt
    }

    RESUME_PARSE {
        string id PK
        string resumeId FK
        string rawText
        json structuredJson
        string parserVersion
    }

    RESUME_REVIEW {
        string id PK
        string resumeId FK
        int score
        json summaryJson
        json missingKeywords
        json suggestionsJson
        string model
    }

    RESUME_REVIEW_HISTORY {
        string id PK
        string resumeId FK
        int score
        json summaryJson
        json missingKeywords
        json suggestionsJson
        string model
        datetime createdAt
    }

    JOB {
        string id PK
        string userId FK
        string company
        string role
        enum status "Saved | Applied | Interview | Offer | Rejected"
        string location
        string link
        json interviewRounds
        string notes
        string contactName
        string contactEmail
        string followUp
        datetime createdAt
    }
```

</details>

## API reference

### Résumés

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/resumes` | List user resumes with search (`q`), `status`, and `dateRange` filters |
| `POST` | `/api/resumes/upload` | Upload resume file (`multipart/form-data`) and trigger AI evaluation |
| `GET` | `/api/resumes/[id]` | Fetch detailed parse data, AI feedback report, and revision history |
| `DELETE`| `/api/resumes/[id]` | Delete resume record and associated storage file |
| `PATCH` | `/api/resumes/[id]` | Change the target role or level |
| `POST` | `/api/resumes/[id]/rerun` | Request another review |
| `GET` | `/api/resumes/[id]/download` | Retrieve an uploaded file |

### Applications

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/jobs` | Get paginated list of job applications with filters (`q`, `status`, `dateRange`) |
| `POST` | `/api/jobs` | Create a new job tracker record |
| `GET` | `/api/jobs/[id]` | Get single job details including interview rounds and notes |
| `PATCH` | `/api/jobs/[id]` | Update job stage, details, notes, or interview rounds |
| `DELETE`| `/api/jobs/[id]` | Remove job from tracker |

### Dashboard and analytics

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/dashboard/overview` | Composite metrics: latest score, score delta, conversion rate, weekly goals |
| `GET` | `/api/me` | Fetch synchronized database user record for current Clerk session |

## Contributing

For a change to the review pipeline, include a regression test and describe how you verified the result. Use fictional résumé data in examples. Run `npm test` and `npm run lint` before opening a pull request.

## License/

This project is licensed under the MIT License.

---

<div align="center">
Made with ❤️ by <a href="https://github.com/Aryan-Dahiya-23">Aryan Dahiya</a>
</div>
