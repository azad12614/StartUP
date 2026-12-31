# StartUp

A startup directory web app. Users sign in with GitHub, post startup pitches, and browse, search, and view other pitches.

## Tech stack

- Next.js 15 (App Router, canary) and React 19
- TypeScript 5
- Tailwind CSS 3 with shadcn/ui components on Radix primitives
- Auth.js (NextAuth v5 beta) with GitHub login
- Sanity v3 as the content backend, with Studio at `/studio`
- Markdown editing with `@uiw/react-md-editor` and rendering with `markdown-it`
- ESLint 9 and `next lint`

## Getting started

Requirements: Node.js and npm 10.9.1.

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create `.env.local` and fill in the values listed in `.env.example`:

   ```bash
   cp .env.example .env.local
   ```

   | Variable | Purpose |
   | --- | --- |
   | `AUTH_SECRET` | Secret used by Auth.js to sign sessions |
   | `AUTH_GITHUB_ID` | GitHub OAuth app client ID |
   | `AUTH_GITHUB_SECRET` | GitHub OAuth app client secret |
   | `NEXT_PUBLIC_SANITY_PROJECT_ID` | Sanity project ID |
   | `NEXT_PUBLIC_SANITY_DATASET` | Sanity dataset name |
   | `NEXT_PUBLIC_SANITY_API_VERSION` | Sanity API date version |
   | `SANITY_WRITE_TOKEN` | Sanity token with write access |

3. Start the dev server:

   ```bash
   npm run dev
   ```

   This runs `npm run typegen` first, then starts Next.js.

Open http://localhost:3000 for the app and http://localhost:3000/studio for Sanity Studio.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Run typegen, then start the dev server |
| `npm run build` | Run typegen, then build for production |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |
| `npm run typegen` | Extract the Sanity schema and generate types |

## Project layout

- `app/` - Next.js routes, including `(root)` pages and `studio`
- `components/` - UI components such as `StartupCard`, `StartupForm`, and `SearchForm`
- `lib/` - Server actions, validation, and utilities
- `sanity/` - Sanity config, schemas (`startup`, `author`, `playlist`), queries, and clients
- `auth.ts` - Auth.js configuration
