# CLAUDE.md

Guidance for Claude (and other contributors) working in this repository.

## Tech Stack

**Language:** JavaScript

**Technologies:** MERN Stack (MongoDB, Express, React, Node.js) + Claude API

## Project Structure

```
/client          # React frontend
  /src
    /components
    /pages
    /hooks
    /services     # API calls (incl. Claude API wrappers)
    /utils
/server           # Express + Node backend
  /routes
  /controllers
  /models         # Mongoose schemas
  /middleware
  /services       # Claude API integration, business logic
  /config
.env              # Environment variables (never commit)
```

## Naming Conventions

- **Variables:** camelCase, named clearly to reflect their purpose/meaning
- **Functions:** camelCase, verb-first (e.g. `getUserProfile`, `calculateTotal`)
- **React Components:** PascalCase (e.g. `UserCard.jsx`, `NavBar.jsx`)
- **Files (non-component):** camelCase (e.g. `authService.js`, `dbConnect.js`)
- **Constants:** UPPER_SNAKE_CASE (e.g. `MAX_RETRIES`, `API_BASE_URL`)
- **Mongoose Models/Schemas:** PascalCase, singular (e.g. `User`, `Order`)
- **MongoDB Collections:** lowercase, plural (auto-pluralized by Mongoose)
- **Routes:** kebab-case (e.g. `/api/user-profile`)
- **Branches:** `type/short-description` (e.g. `feature/user-auth`, `fix/login-bug`)

## Code Style

- Use ES modules (`import`/`export`), not CommonJS (`require`)
- Prefer `async/await` over `.then()` chains
- Use arrow functions for callbacks and inline functions
- Destructure props and objects where it improves readability
- Keep components small and single-purpose; extract logic into hooks or services
- Centralize API calls in `/services`, don't call `fetch`/`axios` directly in components

## Environment Variables

- Store secrets (DB URI, Claude API key, JWT secret) in `.env`
- Never commit `.env` — ensure it's in `.gitignore`
- Access via `process.env.VARIABLE_NAME` on the server only

## Claude API Usage

- All Claude API calls go through a dedicated service (e.g. `server/services/claudeService.js`)
- Never expose the API key to the client — all Claude API requests are proxied through the Express backend
- Handle streaming responses and errors gracefully; wrap calls in try/catch

## Error Handling

- Backend: use centralized error-handling middleware; return consistent JSON error shapes (`{ error: { message, code } }`)
- Frontend: handle API errors in the service layer; show user-friendly messages in the UI

## Testing

- Backend: Jest + Supertest for route/controller testing
- Frontend: Jest + React Testing Library for components
- Aim to test critical business logic and API integration points first

## Git Workflow

- Commit messages: imperative mood, concise (e.g. `Add user auth middleware`)
- One logical change per commit
- Open PRs against `main`/`develop` with a clear description of changes