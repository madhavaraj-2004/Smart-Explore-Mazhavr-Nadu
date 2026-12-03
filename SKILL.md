---
name: smart-explore-mazhavar-nadu
description: Help AI agents understand, extend, test, and package the Smart Explore Mazhavar Nadu heritage-tourism web application.
version: 1.0.0
---

# Smart Explore Mazhavar Nadu

## Overview

Smart Explore Mazhavar Nadu is a regional heritage-tourism explorer for Salem, Dharmapuri, Krishnagiri, and Namakkal in Tamil Nadu. It combines district and attraction pages, cultural and nature content, an interactive 3D showcase, authentication, user-submitted district posts, district video management, and a question-answer assistant based on a local JSON knowledge base.

The application is a React/Vite frontend with a Python/FastAPI backend and MongoDB persistence. It is not an Express-based MERN server. The assistant currently retrieves answers from local prompt/completion records with keyword matching and RapidFuzz scoring; it does not call an external generative-AI API.

## When to Use This Skill

Use this skill when an agent needs to:

- Add or update heritage-site descriptions, district guides, attractions, cultural context, or regional travel recommendations.
- Build itinerary or tourism-assistant behavior using the existing district content and Q&A data.
- Change React pages, reusable components, routes, responsive navigation, or the interactive Three.js/R3F scene.
- Extend the FastAPI authentication, AI Q&A, district-post, admin, or district-video endpoints.
- Work with MongoDB models, environment-based configuration, frontend API clients, or the repository's full-stack React + FastAPI + MongoDB patterns.
- Run the existing frontend/backend checks or prepare a clean source distribution.

Do not treat this repository as a MERN/Express backend. Preserve its React + FastAPI architecture unless the task explicitly asks for a migration.

## Core Capabilities & Architecture

### Frontend

- `frontend/src/main.jsx` mounts the React application; `frontend/src/App.jsx` defines routes with React Router and lazy-loads the secondary pages.
- `frontend/src/layouts/MainLayout.jsx` composes the standard site shell, navigation, footer, authentication modal, and assistant. `AdminLayout.jsx` hosts the admin area.
- Reusable UI is in `frontend/src/components/`, including `Navbar`, `Sidebar`, `HeroSection`, district/place cards, authentication forms, `AIAssistant`, and `ThreeScene`.
- Main routes include `/` and `/admin`. The main layout also defines `/about`, `/attractions`, `/street-view/:attractionId`, `/salem`, `/dharmapuri`, `/krishnagiri`, `/namakkal`, and `/district-posts`; these routes require sign-in. Unknown routes redirect to `/`.
- Attraction/category/gallery content is maintained in `frontend/src/data/siteContent.js`; 360-degree attraction metadata is in `frontend/src/data/attractions360.js`. District pages and media use assets under `frontend/src/assets/` and `frontend/public/`.
- The 3D scene uses React Three Fiber, Drei, and Three.js. It tries `/models/temple.glb` and falls back to a built-in primitive when the model is unavailable.
- Frontend API calls are grouped in `frontend/src/api/` and share the Axios client in `client.js`. Configure its backend URL with `VITE_API_BASE_URL`.

### Backend

- `backend/main.py` creates the FastAPI app, configures CORS, performs startup configuration/database checks, and mounts the routers.
- `backend/routes/auth.py` implements `/signup`, `/login`, and `/me`.
- `backend/routes/ai.py` implements `POST /ai/chat`. It loads `backend/data/qa_dataset.json`, normalizes common misspellings, scores local prompt matches with keyword and RapidFuzz matching, and returns the best completion or a no-match reply.
- `backend/routes/district_posts.py` implements create/list/read/update/delete operations at `/district-posts`, storing post data and optional validated image data in MongoDB.
- `backend/routes/admin.py` provides admin-protected user listing, counts, registration summaries, and CSV export under `/admin`.
- `backend/routes/videos.py` provides public video listing and admin-protected writes at `/api/videos`. `backend/routes/compat.py` preserves `/users` and `/videos` aliases.
- `backend/models/user.py` and `backend/models/district_post.py` define response/data models. `backend/database.py` configures MongoDB collections and indexes using environment variables.
- `Mazhava_data.json` is a repository-level regional data file; the assistant's active Q&A corpus is `backend/data/qa_dataset.json`.

### Configuration and checks

- Backend dependencies are listed in `backend/requirements.txt`; frontend dependencies and commands are in `frontend/package.json`.
- Copy `backend/.env.example` to a local, untracked `backend/.env` and set real values there. Frontend configuration is documented by `frontend/.env.example`.
- Tests live in `backend/tests/`; `scripts/smoke_test.py` checks the deployed API. GitHub Actions workflows are under `.github/workflows/`.
- Operational and deployment guidance is in `docs/production-runbook.md`, `docs/deployment-env.md`, and `backend/run setup.md`.

## Step-by-Step Usage Instructions for AI Agents

1. **Inspect before editing.** Read the relevant route, page/component, API client, model/data file, and related tests. Check whether a similar component, helper, or endpoint already exists.
2. **Confirm the correct layer.** Put visual/page behavior in `frontend/src/`; API requests in `frontend/src/api/`; HTTP behavior in `backend/routes/`; persistence access in `backend/database.py` and existing models.
3. **Use repository data as the source of truth.** Keep district names and Q&A content consistent with `Mazhava_data.json`, `frontend/src/data/`, and `backend/data/qa_dataset.json`. Do not claim that the assistant uses embeddings or a hosted LLM unless that implementation is added.
4. **Preserve routing and access controls.** Keep protected frontend pages behind `ProtectedRoute` and privileged backend operations behind the existing authenticated admin dependency. Validate inputs and follow the route's existing response/error patterns.
5. **Keep secrets external.** Use environment variables for credentials and service configuration. Never add actual secrets to source, documentation, examples, fixtures, or generated archives. Treat `.env.example` as names and safe defaults only.
6. **Make focused changes.** Reuse existing components and API clients, retain responsive behavior, and avoid adding analytics, telemetry, browser-history collection, or third-party services without explicit approval and privacy review.
7. **Validate the change.** For backend changes, run `python -m unittest discover -s backend/tests -v`. For frontend changes, run `npm run lint` and `npm run build` from `frontend/`. Run the smoke test only when a configured API is available.
8. **Package deliberately.** Include source, required assets, docs, safe example configuration, and this `SKILL.md`; omit dependencies, secrets, caches, generated build output, and duplicate wrapper copies.

## Security & Privacy Compliance

- The source no longer contains fallback JWT signing secrets or default admin login credentials. API startup requires `JWT_SECRET_KEY` configured to at least 32 bytes; admin login is available only when both `ADMIN_EMAIL` and `ADMIN_PASSWORD` are configured. Example environment files leave credential values blank.
- The browser activity-history feature was removed. The frontend no longer records visited districts or clicked places in local storage, and chat requests no longer include browsing-activity data.
- No third-party analytics or behavioral-tracking scripts were identified in the application source. Admin-only analytics summarize registered-account data; they are not browsing-history analytics.
- This is not a zero-data-processing application: sign-up collects name, date of birth, mobile number, email, address/location, and password (stored as a hash); admin endpoints can display/export account information. Chat messages are sent to the configured backend. Deployers must disclose these data flows and apply suitable retention/access controls.
- Some content references remotely hosted Unsplash images. Browsers make requests to those hosts when those images are rendered; self-host assets if deployment policy requires avoiding third-party asset requests.
- Environment examples are not production credentials. Generate secrets outside source control, keep `.env` files out of distributions, and configure CORS/database access for the deployment environment.
