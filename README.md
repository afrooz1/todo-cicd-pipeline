# Todo App CI/CD Pipeline

A CI/CD pipeline that tests, containerizes and deploys a React and Node.js to-do app.

**Live demo:** https://todo-cicd-pipeline-latest.onrender.com/

## Pipeline

```
Push / PR -> Test -> Build image -> Publish (main) -> Deploy (main) -> Smoke test
```

| Stage | What happens |
|---|---|
| Test | Backend tests run on a clean machine |
| Build | Docker image is built only if tests pass |
| Publish | Image is tagged with the commit ID and pushed to GitHub Container Registry |
| Deploy | Render deploys that image |
| Smoke test | `/api/items` is checked for a response |

## Tech stack

React, Node.js, Express, Docker, GitHub Actions, GitHub Container Registry, Render

## What I solved

- Fixed a test permission error using the `SQLITE_DB_LOCATION` variable
- Reduced production dependency vulnerabilities from 21 (2 critical) to 1 high (Dec 2026)

## Run locally

Requires Docker with Compose.

```
git clone https://github.com/afrooz1/todo-cicd-pipeline
cd todo-cicd-pipeline
docker compose up --watch
```

Open http://localhost

## Next improvements

- Automated security scanning
- Persistent database
- Deployed version verification

## Credits

Application from [docker/getting-started-todo-app](https://github.com/docker/getting-started-todo-app), licensed under Apache-2.0.
My changes: CI/CD pipeline, backend dependency updates and this README.
