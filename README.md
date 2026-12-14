# Todo App CI/CD Pipeline

An automated CI/CD pipeline for a containerized React and Node.js application, built with GitHub Actions, Docker, GitHub Container Registry (GHCR), and Render.

**Live Demo:** https://todo-cicd-pipeline-latest.onrender.com/

## Architecture

```text
Developer Push / Pull Request
             |
             v
       GitHub Actions
             |
             v
       Backend Tests
             |
             v
       Docker Build
             |
       Is main branch?
          /       \
        No         Yes
        |           |
      Stop       Push Image
                 to GHCR
                    |
                    v
              Deploy to Render
                    |
                    v
               Smoke Test
```

## Pipeline Stages

| Stage | Description |
|---|---|
| Testing | Installs dependencies and runs backend tests using Node.js 22. |
| Build | Builds the Docker image after successful tests. |
| Publish | Pushes the image to GHCR on the `main` branch with commit SHA and `latest` tags. |
| Deploy | Triggers Render deployment using a GitHub Actions secret. |
| Smoke Test | Checks the deployed `/api/items` endpoint. |

## Technology Stack

- **Application:** React, Node.js, Express
- **CI/CD:** GitHub Actions
- **Containerization:** Docker, Docker Compose
- **Image Registry:** GitHub Container Registry
- **Deployment:** Render
- **Testing:** Node.js test scripts, API smoke testing

## Key Implementation Details

- Automated backend testing on pushes and pull requests.
- Docker build depends on successful backend tests.
- Conditional image publishing on the `main` branch.
- Commit-based image tagging for version identification.
- Automated deployment trigger and post-deployment API verification.

## Challenges and Improvements

- Resolved a SQLite test database permission issue using `SQLITE_DB_LOCATION`.
- Updated backend dependencies and reduced reported production vulnerabilities from 21 to 1 high-severity finding at the time of review.

## Run Locally

**Prerequisite:** Docker and Docker Compose.

```bash
git clone https://github.com/afrooz1/todo-cicd-pipeline.git
cd todo-cicd-pipeline
docker compose up --watch
```

Open `http://localhost` in your browser.

## Future Improvements

- Add automated security scanning.
- Configure persistent database storage.
- Improve deployment verification and recovery.

## Credits

The application is based on [Docker's Getting Started Todo App](https://github.com/docker/getting-started-todo-app), licensed under Apache-2.0.

My contribution: CI/CD pipeline implementation, backend dependency updates, and project documentation.

## Credits

Application from [docker/getting-started-todo-app](https://github.com/docker/getting-started-todo-app), licensed under Apache-2.0.
My changes: CI/CD pipeline, backend dependency updates and this README.
