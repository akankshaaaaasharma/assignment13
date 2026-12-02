# JWT- Login and Registration with Playwright Tests

FastAPI app with JWT login/registration, simple HTML pages, Playwright E2E tests, and a GitHub Actions pipeline that pushes a Docker image.

## Run the App

    docker compose up --build

Then open:
- Register: http://127.0.0.1:8001/register
- Login: http://127.0.0.1:8001/login
- API docs: http://127.0.0.1:8001/docs

Stop with `docker compose down`.

## Run the Tests

    playwright install --with-deps chromium
    pytest tests/e2e

The app needs to be running first.

## What the E2E Tests Cover

- Register with valid data: success message
- Login with correct credentials: success, token stored
- Register with a short password: error shown
- Login with a wrong password: 401, "invalid credentials" shown

## CI/CD

On every push, GitHub Actions starts the DB and server, runs the Playwright tests, and if they all pass, builds and pushes the image to Docker Hub.

## Docker Hub

https://hub.docker.com/r/<your-username>/<your-image-name>

## Screenshots

![Register page](screenshots/register-page.png)
![Login page](screenshots/login-page.png)
![Playwright tests](screenshots/playwright-tests.png)
![GitHub Actions](screenshots/github-actions.png)

## Reflection

See [REFLECTION.md](REFLECTION.md).