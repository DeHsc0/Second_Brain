# Second Brain

Second Brain is an AI-powered personal knowledge workspace built with Next.js. It helps you organize saved links, YouTube videos, code snippets, and notes into collections, generate summaries with Gemini, and find relevant content using vector similarity search.

## Features

- **Collections** - Organize related content under named collections.
- **Multiple content types** - Save webpages, YouTube videos, code snippets, and notes.
- **AI summaries** - Generate concise summaries with Google Gemini.
- **Web and YouTube extraction** - Pull readable webpage text or available YouTube transcripts before summarization.
- **Semantic search** - Embed summaries with Gemini and retrieve the closest matches using PostgreSQL + `pgvector`.
- **Clerk authentication** - Sign-in, sign-out, user sessions, and user lifecycle webhooks.
- **Collection and content management** - Create, edit, delete, and browse saved knowledge.

## Tech Stack

| Area | Technology |
| --- | --- |
| Application | Next.js 15, React 19, TypeScript |
| Styling | Tailwind CSS 4 |
| Authentication | Clerk |
| Database | PostgreSQL |
| Database access | Prisma ORM extension / PostgreSQL ORM |
| Vector search | `pgvector` |
| AI | Google Gemini |
| Web extraction | Axios + Cheerio |
| YouTube transcripts | `youtube-transcript` |
| Containerization | Docker + Docker Compose |

## Prerequisites

- Node.js 22+
- pnpm
- PostgreSQL with the `pgvector` extension available
- A Clerk application
- A Google Gemini API key

## Environment Variables

Create `.env.local` in the project root:

```env
DATABASE_URL=postgresql://USER:PASSWORD@HOST:5432/DATABASE

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...

GEMINI_API_KEY=...
WEBHOOK_SECRET=whsec_...
```

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string used by the application and Prisma configuration |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk browser-side publishable key |
| `CLERK_SECRET_KEY` | Clerk server-side secret key |
| `GEMINI_API_KEY` | Google Gemini API key for summaries and embeddings |
| `WEBHOOK_SECRET` | Svix signing secret used to verify Clerk user webhooks |

## Local Development

1. Install dependencies:

   ```powershell
   pnpm install
   ```

2. Create the PostgreSQL database and enable `pgvector`:

   ```sql
   CREATE EXTENSION IF NOT EXISTS vector;
   ```

3. Apply the SQL migrations from `lib/prisma/migrations/`, then generate the Prisma contract:

   ```powershell
   pnpm run db:generate
   ```

4. Start the development server:

   ```powershell
   pnpm run dev
   ```

5. Open `http://localhost:3000`.

> The `pgvector` migration and PostgreSQL database must be ready before adding content. Each saved summary is embedded as a 1536-dimensional vector.

## Clerk Webhook Setup

The application synchronizes Clerk users with its PostgreSQL `User` table.

1. In the Clerk Dashboard, create a webhook.
2. Set the endpoint to:

   ```text
   https://YOUR_DOMAIN/api/webhook/register
   ```

3. Subscribe to the `user.created` and `user.deleted` events.
4. Copy the Clerk signing secret into `WEBHOOK_SECRET`.

For local testing, expose the Next.js server through a tunnel and register that public HTTPS URL with Clerk.

## Running with Docker

The included Compose file starts the published application image and reads variables from `.env.local`:

```powershell
docker compose up
```

The app is exposed on `http://127.0.0.1:3002`. Docker Compose does not create PostgreSQL or install `pgvector`; `DATABASE_URL` must point to a reachable PostgreSQL server.

To build and run the local Dockerfile instead:

```powershell
docker build -t second-brain .
docker run --env-file .env.local -p 3000:3000 second-brain
```

## Available Scripts

| Command | Description |
| --- | --- |
| `pnpm run dev` | Start the Next.js development server |
| `pnpm run build` | Create a production build |
| `pnpm run start` | Build the app, then start it |
| `pnpm run db:generate` | Generate the database contract |

## Application Routes

| Route | Purpose |
| --- | --- |
| `/` | Landing page |
| `/dashboard` | Collections dashboard |
| `/dashboard/[collectionsId]` | Content within a collection |
| `/api/collections/[userId]` | Create, list, and delete collections |
| `/api/[collectionID]/content` | Create, list, update, and delete content |
| `/api/[collectionID]/search` | Perform semantic collection search |
| `/api/webhook/register` | Receive Clerk user lifecycle webhooks |

## How Semantic Search Works

1. A content summary is generated with Gemini.
2. The summary is converted into a 1536-dimensional embedding.
3. The embedding is stored beside the content in PostgreSQL.
4. A search query receives a matching embedding.
5. PostgreSQL orders collection content by cosine distance and returns the closest five matches.

Search is currently scoped to the selected collection and Clerk user.

## Project Structure

```text
app/                  Next.js pages and API routes
components/           Dashboard, navigation, modal, and landing-page components
lib/
  ai/                 Gemini client setup
  prisma/             Database configuration, schema, and migrations
  types/              Zod schemas and shared types
  Utils/              Webpage and YouTube content extraction
providers/            Dashboard React context
public/               Static assets
```

## Production Notes

- Keep database credentials, Clerk secrets, Gemini keys, and webhook secrets out of source control.
- Use HTTPS for Clerk webhooks.
- Confirm that the hosted PostgreSQL provider supports `pgvector` and that the extension is installed.
- The Docker image is configured for Node.js 22.
