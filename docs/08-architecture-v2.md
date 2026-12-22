# Backend Architecture (V2)

**Date:** 2026-08-05

The backend lives in `server/`, built with Node.js + Express, following a routes/controllers/services layering:

- **Routes** define the API endpoints (e.g. `/health`) and forward the request to the right controller
- **Controllers** receive the request and coordinate the response
- **Services** hold the actual business logic (rules, calculations, database access)

This separation keeps the code organized as the project grows, and makes the automated tests coming in Week 5 easier (Supertest only imports `app`, without depending on tangled routes/controllers).

## Status this week

- [x] Initial structure created (`server/`, `package.json`, ES Modules enabled)
- [x] Separation between `app.js` (app configuration) and `server.js` (server startup)
- [x] Health check route (`/health`) working
