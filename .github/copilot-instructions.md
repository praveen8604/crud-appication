# Copilot instructions for this MERN CRUD app

This repository is a minimal MERN-style CRUD scaffold with a Vite + React frontend in `client/` and an Express/MongoDB backend in `server/`.

Keep instructions concise and actionable for code edits, bug fixes, and feature work.

Architecture (big picture)
- **Frontend:** [client](client) — React + Vite. Entry: [client/src/main.jsx](client/src/main.jsx). Dev server: `npm run dev` in `client/`.
- **Backend:** [server](server) — Express app with a MongoDB connection helper at [server/database.js](server/database.js). Expect routes in `server/routes/`, controllers in `server/controller/`, and Mongoose models in `server/model/`.
- **Dataflow:** Frontend fetches REST endpoints served by Express. Backend uses Mongoose to talk to MongoDB (connection invoked in [server/index.js](server/index.js)).

Critical project specifics
- The MongoDB connection string is currently hard-coded in [server/database.js](server/database.js). Treat it as sensitive and prefer moving it to environment variables (e.g., `process.env.MONGO_URI`).
- `server/index.js` currently creates the Express app and calls the DB connector but does not register routes or call `app.listen` in the checked-in file; expect the dev to add route mounting and server start logic.
- `client/package.json` uses Vite dev commands: `npm run dev`, `npm run build`, `npm run preview`.

Developer workflows
- Start backend (from `server/`):

  - Install: `npm install`
  - Dev: `npm run start` (this runs `nodemon index.js` per `server/package.json`).

- Start frontend (from `client/`):

  - Install: `npm install`
  - Dev: `npm run dev` (Vite with HMR)

- Linting: run `npm run lint` from `client/` to validate ESLint rules.

Patterns & conventions in this repo
- Routes/controllers/models: the project expects a standard separation: add route files under `server/routes/` and mount them in `server/index.js` (example pattern: `app.use('/api/books', require('./routes/books'))`).
- Mongoose models live in `server/model/` and should export the model (e.g., `module.exports = mongoose.model('Book', bookSchema)`).
- Controllers live in `server/controller/` and export handler functions used by routes.

Integration points and TODOs for contributors
- Add CORS and JSON middleware in `server/index.js` when enabling front-end integration:

  - `app.use(express.json())`
  - `app.use(require('cors')())`

- If the frontend will call the backend in development, either enable CORS on the Express app or set up a proxy in Vite. No proxy currently exists.

Security notes (actions for humans/agents)
- The repo contains an exposed connection string in `server/database.js`. Do not commit new secrets. Replace with `process.env.MONGO_URI` and document the env var in README or `.env.example`.

Examples (do this when adding a route)
- Create `server/routes/books.js`:

  - Example export: `const router = require('express').Router(); router.get('/', controller.list); module.exports = router;`

- Mount it in `server/index.js`:

  - `const books = require('./routes/books'); app.use('/api/books', books);`

When to ask for clarification
- If the change touches deployment, environment variables, or secrets, ask the repo owner for target environment details (local dev vs production).
- If a missing behaviour is observed (e.g., server not listening), ask whether the expected server listen/port logic was intentionally removed.

Files to inspect for context
- [server/index.js](server/index.js) (server bootstrap)
- [server/database.js](server/database.js) (DB connection)
- [client/src](client/src) (React components)
- [client/package.json](client/package.json) (dev commands and deps)

If you edit these files, keep changes minimal and explain rationale in the PR description.

---
If you'd like, I can: (1) move the connection string to `process.env.MONGO_URI` and add `.env.example`, (2) add basic `app.listen` and route mounting in `server/index.js`, or (3) scaffold a sample `server/routes/books.js` + `server/model/Book.js`. Which should I do next?
