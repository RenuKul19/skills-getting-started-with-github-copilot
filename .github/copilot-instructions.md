# Copilot Instructions

## Project overview

- This repository contains a small Mergington High School extracurricular activities web app.
- The backend is a FastAPI application in `src/app.py`.
- The frontend is dependency-free HTML, CSS, and JavaScript under `src/static/`.
- Activity data is intentionally stored in memory and resets when the server restarts.

## Architecture and conventions

- Keep the API and static web app in their existing locations.
- Mount static assets in `src/app.py` with the existing `/static` prefix.
- Keep activity names as dictionary keys and student emails as participant strings.
- Preserve the JSON shape used by `GET /activities` and `POST /activities/{activity_name}/signup`.
- Prefer small, synchronous FastAPI route functions unless an implementation explicitly needs async behavior.
- Use `fastapi.HTTPException` with clear status codes and `detail` messages for API errors.
- Keep frontend JavaScript framework-free and DOM-based.
- Use `encodeURIComponent` for dynamic URL path and query-string values.
- Preserve the existing visual style and responsive layout unless the request explicitly changes it.
- Use ASCII by default unless the existing exercise content or user request requires otherwise.

## Validation and API behavior

- Duplicate signups must be rejected.
- Signup must return 404 when an activity name does not exist.
- Signup must not increase capacity beyond `max_participants`.
- Participant changes must update the API data and immediately refresh the visible UI.
- Preserve the existing in-memory data model unless the task explicitly requests persistence.

## Running and testing

- Install dependencies with `python -m pip install -r requirements.txt`.
- Run the app for development with `python src/app.py`, or use the VS Code launch configuration named `Launch Mergington WebApp`.
- The app is available at `http://localhost:8000`; API documentation is at `http://localhost:8000/docs`.
- Static frontend files are served from `/static/index.html`.
- Use `pytest` for backend tests when tests are present. For example: `pytest -q`.
- Add focused tests under `tests/` for API behavior changes; use FastAPI's test client and `pytest`.
- There is no frontend build step or package manager.

## Making changes

- Read `src/app.py`, the relevant `src/static/` file, and `src/README.md` before changing behavior.
- Make the smallest complete change that satisfies the request.
- Validate both API behavior and the frontend flow for registration and participant changes.
- Do not change `.github/steps/`, `.github/workflows/`, or exercise images unless the task explicitly concerns repository exercise infrastructure.
- Keep commit and PR descriptions concise and tied to the implemented behavior.
