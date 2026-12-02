# Pixora – Containerized

A full-stack Instagram-like app (Angular 21 + Django 6 + PostgreSQL), fully containerized with Docker Compose.

## Table of Contents

- [Quickstart](#quickstart)
- [Services](#services)
- [Environment variables](#environment-variables)
- [Usage](#usage)
- [Verify](#verify)
- [Troubleshooting](#troubleshooting)
- [CI/CD and Deployment](#cicd-and-deployment)
- [API Overview](#api-overview)

## Quickstart

Clone the repository:

```bash
git clone git@github.com:MatzeRB26/pixora-container.git
```

```bash
cd pixora-container
```

Create your `.env` from the example and replace the placeholders (`SECRET_KEY`, `DB_PASSWORD`):

```bash
cp example.env .env
```

Build and start all services:

```bash
docker compose up -d --build
```

Load sample data (optional):

```bash
docker compose exec backend python manage.py seed_db
```

Open **http://localhost:4200** and log in with `armin_admin` / `password123` (seed superuser with a publicly known password – local testing only, never run `seed_db` on a server).

## Services

| Service    | Image                                  | Host port | Container port | Purpose                                        |
|------------|----------------------------------------|-----------|----------------|------------------------------------------------|
| `frontend` | built from `frontend/Dockerfile`       | 4200      | 8080           | nginx serves Angular, proxies `/api` and `/admin` |
| `backend`  | built from `backend/Dockerfile`        | 8000 (localhost only)      | 8000 | Django REST API with gunicorn, healthcheck on `/api/health/` |
| `db`       | `postgres:17-alpine`                   | –         | 5432           | PostgreSQL (internal only, no host port)       |

**Networks**
- `frontend`: frontend ↔ backend
- `backend`: backend ↔ db (frontend has no access to the database)

**Volumes**

| Volume   | Mounted at                                          | Content                         |
|----------|-----------------------------------------------------|---------------------------------|
| `pgdata` | `/var/lib/postgresql/data` (db)                     | Database files                  |
| `media`  | `/app/media` (backend), `/var/www/media` (frontend, read-only) | Uploaded images, seed images |
| `static` | `/app/staticfiles` (backend), `/var/www/static` (frontend, read-only) | Django static files (admin) |

## Environment variables

All variables are read from `.env`. `SECRET_KEY` and `DB_PASSWORD` are **required**: without them `docker compose` refuses to start. All other values have safe defaults in `compose.yaml`.

| Variable               | Default                                         | Description                          |
|------------------------|-------------------------------------------------|--------------------------------------|
| `SECRET_KEY`           | **required**                                    | Django secret key (JWT signing)      |
| `DEBUG`                | `False`                                         | Django debug mode                    |
| `ALLOWED_HOSTS`        | `localhost,127.0.0.1`                           | Allowed host names                   |
| `CORS_ALLOWED_ORIGINS` | `http://localhost:4200,http://127.0.0.1:4200`   | Allowed CORS origins                 |
| `MAX_IMAGE_SIZE_MB`    | `5`                                             | Max upload size per image            |
| `DB_NAME`              | `pixora`                                        | PostgreSQL database name             |
| `DB_USER`              | `pixora`                                        | PostgreSQL user                      |
| `DB_PASSWORD`          | **required**                                    | PostgreSQL password                  |
| `PIX_FRONTEND_PORT`    | `4200`                                          | Host port for the frontend           |
| `PIX_BACKEND_PORT`     | `8000`                                          | Host port for the backend            |

The backend connects to PostgreSQL via the service name `db` (`DB_HOST=db`), not `localhost`.

## Usage

Build the images only:

```bash
docker compose build
```

Start:

```bash
docker compose up -d
```

Stop (containers are kept):

```bash
docker compose stop
```

Restart:

```bash
docker compose restart
```

Stop and remove containers (data in volumes is kept):

```bash
docker compose down
```

Remove everything **including all data**:

```bash
docker compose down -v
```

## Verify

All containers should be `healthy`:

```bash
docker compose ps
```

- **Frontend:** open http://localhost:4200
- **Backend via frontend:** log in – this calls `/api/auth/login/` through nginx
- **Django admin:** http://localhost:4200/admin
- **Backend directly:** `curl http://localhost:8000/api/health/` → `{"status":"ok"}` (port 8000 is bound to localhost only)

Check that all migrations ran against PostgreSQL:

```bash
docker compose exec backend python manage.py showmigrations
```

## Troubleshooting

Show the logs of a service:

```bash
docker compose logs -f backend
```

- **`required variable ... is missing a value`:** you have no `.env` yet – run `cp example.env .env` and set `SECRET_KEY` and `DB_PASSWORD`.
- **Backend not starting:** check `DB_PASSWORD` in `.env`. If you changed it after the first start, the old password is still stored in the `pgdata` volume – run `docker compose down -v` (deletes all data) and start again.
- **Port already in use:** change `PIX_FRONTEND_PORT` or `PIX_BACKEND_PORT` in `.env`.
- **Images not loading:** check the frontend logs with `docker compose logs frontend`.

## CI/CD and Deployment

### Workflows

| Workflow | File | Trigger | What it does |
|---|---|---|---|
| Testing | `.github/workflows/testing.yaml` | Pull request to `main`, new commits on the PR, called by the build workflow | Backend: ruff lint + Django tests. Frontend: lint, type check (`tsc --noEmit`), production build |
| Build and Publish | `.github/workflows/build.yaml` | Pull request to `main`, push/merge to `main`, push of a Git tag `v*` or `test-*` | Always runs the tests first. On PRs and `main`: builds both images (no push). On tags: builds and pushes both images to GHCR |
| Deploy | `.github/workflows/deploy.yaml` | Manual only (`workflow_dispatch`), Git tags only | Copies `compose.yaml` and `deploy/deploy.sh` to the VM over SSH, pulls the images for the selected tag, starts the stack and runs health checks |

If the tests fail, no image is built or published (`needs: tests`).

### Image name and tag format

```text
ghcr.io/matzerb26/pixora-backend:<git-tag>
ghcr.io/matzerb26/pixora-frontend:<git-tag>
```

- The image tag is always **exactly the Git tag** (e.g. `v1.0.0-rc`, `test-3`). The Git tag is the release identity.
- The tag is validated in the workflow before it is used (allowed: letters, digits, `.`, `_`, `-`).
- **No `latest` tag** is ever created or published.
- The packages are **private**. Pulling requires a token with `read:packages`.
- Note: The "Latest" badge on the GitHub package page only marks the newest upload. It is **not** a Docker tag.

### GitHub environment, secrets and variables

All deployment credentials live in the protected GitHub environment **`production`** (Settings → Environments), not in the repository and not in the workflow files.

**Protection rules of `production`:**

- **Required reviewer:** every deployment waits for manual approval before it starts.
- **Deployment tags only:** only Git tags matching `v*` or `test-*` may deploy. A deployment from a branch is blocked.
- **Admin bypass disabled:** the rules also apply to repository admins.

**Environment secrets:**

| Name | Purpose |
|---|---|
| `SSH_HOST` | Public address of the cloud VM |
| `SSH_PRIVATE_KEY` | Private ed25519 key of the dedicated `deploy` user (used only by GitHub Actions) |
| `SSH_KNOWN_HOSTS` | Host key of the VM, so the SSH connection is verified (`StrictHostKeyChecking=yes`, protects against man-in-the-middle) |
| `GHCR_READ_TOKEN` | Classic personal access token with **only** `read:packages`. The VM uses it to pull the private images |

**Environment variables:**

| Name | Value | Purpose |
|---|---|---|
| `SSH_USER` | `deploy` | Dedicated deployment user on the VM (member of the `docker` group, no `sudo`) |

**Not stored in GitHub:**

- `GITHUB_TOKEN` is created automatically per run. The build workflow uses it to push images (`packages: write` only in the publish job).
- Application secrets (`SECRET_KEY`, `DB_PASSWORD`, …) are **never** stored in GitHub. They are generated on the VM (see [Remote environment file](#remote-environment-file)).

### Manual deployment (step by step)

Deployment is never automatic. A developer starts it for one Git tag, and a reviewer must approve it.

1. **Create and push a Git tag** (e.g. a release candidate):

   ```bash
   git tag v1.0.0-rc
   git push origin v1.0.0-rc
   ```

2. **Wait for "Build and Publish"** to finish green in the Actions tab. The tests run first, then both images are pushed to GHCR with the tag `v1.0.0-rc`.
3. Go to **Actions → Deploy → Run workflow**.
4. Under **"Use workflow from"** switch to **Tags** and select the tag (e.g. `v1.0.0-rc`). Click **Run workflow**.
5. Open the run and click **Review deployments → production → Approve and deploy**.
6. The workflow then:
   1. checks that a Git tag (not a branch) was selected and that the tag name is valid
   2. sets up SSH with the deploy key and the known host key
   3. copies `compose.yaml` and `deploy/deploy.sh` to `/opt/pixora` on the VM
   4. runs `deploy.sh` on the VM: create `.env` if missing → log in to GHCR (read-only) → pull the images for the tag → `docker compose up -d --wait` → health check
   5. runs a smoke test from outside against the public frontend port
   6. removes the SSH key from the runner (always, even if a step failed)
7. The run is green → the selected version is live. If any step fails, the run stops at that step with a clear error.

> [!NOTE]
> `workflow_dispatch` only shows the "Run workflow" button when the workflow file exists on the repository's default branch. See [Design decisions](#design-decisions).

### Remote environment file

The application secrets are created **on the VM** by `deploy/deploy.sh` and never leave it.

- **File:** `/opt/pixora/.env` (next to `compose.yaml`).
- **Missing → created once:** `SECRET_KEY` and `DB_PASSWORD` are generated with `openssl rand`. `DEBUG=False`, `ALLOWED_HOSTS` and `CORS_ALLOWED_ORIGINS` are set to the VM's public address. The file is created with `umask 077` (permissions `600`, readable only by the `deploy` user).
- **Exists → kept unchanged:** the script never overwrites an existing `.env`. The log shows `Existing .env found - keeping it unchanged`.
- **Changing a value:** edit `/opt/pixora/.env` on the VM by hand, then deploy again.
- The contents of `.env` are never printed in the workflow logs.
- `PIX_BACKEND_PORT=8001` on the VM, because port 8000 is already used by another project there.
- A safe example with placeholders is in [`example.env`](example.env). A real `.env` is never committed (`.gitignore`).

### Health check

A deployment only counts as successful when three checks pass:

1. **Compose health checks:** `docker compose up -d --wait --wait-timeout 180` waits until all containers report `healthy`. If not, the step fails.
2. **On the VM:** `curl -fsS http://127.0.0.1:8001/api/health/` checks the backend directly. The backend port is bound to `127.0.0.1` and is not reachable from outside.
3. **From outside (GitHub runner):** a smoke test calls `http://<VM>:4200/api/health/` (backend through the frontend's nginx proxy) and `http://<VM>:4200/` (frontend). It retries 5 times to give the app time to start.

If any check fails, the workflow run fails and shows red.

### Rollback

A rollback is a normal deployment of an **older Git tag**. No extra script is needed.

1. Go to **Actions → Deploy → Run workflow**.
2. Under **"Use workflow from" → Tags**, select the previous working tag (e.g. `test-3`).
3. **Run workflow → Review deployments → Approve and deploy.**
4. The VM pulls the older images and recreates the containers. The `.env` and the data in the Docker volumes (database, uploaded images) stay unchanged.

The currently deployed tag is written to `/opt/pixora/DEPLOYED_TAG` on the VM.

> [!WARNING]
> Only roll back to a tag whose images worked. `test-2` has a broken backend image (`entrypoint.sh` was not executable) and must not be used.

> [!CAUTION]
> **Limitation:** Database migrations are not rolled back automatically. If a newer version changed the database schema, an older image may not work with it. In this project no tag changes the schema.

### Design decisions

- **Default branch `main` is hardcoded** in the workflow triggers (`branches: [main]`). This is the documented assumption for this repository.
- **Testing the deploy workflow before the merge:** `workflow_dispatch` only works when the workflow exists on the default branch. Because this branch may only be merged after approval, the default branch was **temporarily** switched to `pixora-deployment` for testing and switched back to `main` afterwards.
- **Merge build after approval:** the build on `main` runs when the PR is merged after the review. Until then, publishing was tested with the tags `test-1`, `test-2`, `test-3` (a new tag per run).
- **Compose file is not changed (retag approach):** the approved `compose.yaml` uses the local image names `pixora-backend:1.0.0` / `pixora-frontend:1.0.0`. The deploy script pulls `ghcr.io/...:<git-tag>` and tags it with these local names, then runs `docker compose up --no-build`. This keeps the approved Compose file untouched.
- **Tests run twice on PRs:** `testing.yaml` runs on its own (clear separate check) and again inside `build.yaml` via `workflow_call` (so no image is built without passing tests). Simplicity over saving a few CI minutes.
- **No frontend unit tests:** the template has no `*.spec.ts` files. The frontend checks are lint, type check and a production build as a smoke test.
- **Backend lint with ruff:** pinned version, rules `E4`, `E7`, `E9`, `F` (real errors and unused/undefined names). Django migrations are excluded. The default rule set reported many false positives for Django models.
- **No third-party Docker actions:** login, build and push use the plain `docker` CLI. All remaining actions (`checkout`, `setup-python`, `setup-node`, `pnpm/action-setup`) are **pinned to commit SHAs**.
- **Safe tag and variable handling:** GitHub expressions are passed into scripts as environment variables (not inline in `run:`), to prevent script injection. The tag name is validated with a regex before use.
- **Least privilege:** `contents: read` for all workflows, `packages: write` only in the publish job. Private GHCR packages, the VM only gets a read-only token (`read:packages`). A classic PAT is used because fine-grained tokens do not fully support GHCR. The login is removed after every deployment (`docker logout` via `trap`).
- **Dedicated `deploy` user:** own SSH key, no `sudo`. Caveat: membership in the `docker` group is effectively root access on the VM.
- **Firewall:** `ufw` denies all incoming traffic except SSH and the required web ports (Pixora: `4200`). Docker can bypass `ufw` for published ports, so the backend port is additionally bound to `127.0.0.1`.
- **One deployment at a time:** a `concurrency` group prevents two deployments from running in parallel.

### Troubleshooting (CI/CD)

- **First push to GHCR fails with `denied`:** happens when the package is created for the first time. "Re-run failed jobs" fixes it.
- **`exec /app/entrypoint.sh: permission denied` on the VM:** the script was committed from Windows without the executable bit. Fixed with `git update-index --chmod=+x backend/entrypoint.sh`.
- **"This branch had an error being deployed" in the PR:** this comes from an intentional negative test (deploying from a branch). The protection rules blocked it as expected.

### Evidence

| What | Checklist item | Link |
|---|---|---|
| Tests on a pull request (re-run after a new commit) | PR runs tests, new commit starts checks again | [Testing run](https://github.com/MatzeRB26/pixora-container/actions/runs/46661822079) |
| Image build on a pull request (no push) | Build on PR updates | [Build and Publish run](https://github.com/MatzeRB26/pixora-container/actions/runs/46661822482) |
| Tag `v1.0.0-rc` → tests → publish to GHCR | Tests before publishing, image tag = Git tag | [Build and Publish run](https://github.com/MatzeRB26/pixora-container/actions/runs/46000519296) |
| GHCR packages (private, no `latest` tag) | Versioned images, no `latest` | [pixora-backend](https://github.com/MatzeRB26/pixora-container/pkgs/container/pixora-backend), [pixora-frontend](https://github.com/MatzeRB26/pixora-container/pkgs/container/pixora-frontend) |
| First deployment: `.env` created, then startup failed (`test-2`) | Env file created when missing, clear failure | [Deploy run](https://github.com/MatzeRB26/pixora-container/actions/runs/45992552132) |
| Deployment from a branch is blocked | Deploy only for Git tags | [Deploy run](https://github.com/MatzeRB26/pixora-container/actions/runs/45999735437) |
| Manual deployment of `v1.0.0-rc` with approval, existing `.env` kept | Successful manual deployment, env file unchanged, health check | [Deploy run](https://github.com/MatzeRB26/pixora-container/actions/runs/46000731955) |
| Rollback to `test-3` | Roll back to an earlier tag | [Deploy run](https://github.com/MatzeRB26/pixora-container/actions/runs/46016751719) |
| Merge into `main` builds the images | Merge build | [Build and Publish run](https://github.com/MatzeRB26/pixora-container/actions/runs/46890014597) |

## API Overview

| Method | Endpoint                          | Description              |
|--------|-----------------------------------|--------------------------|
| POST   | `/api/auth/register/`             | Register a new user      |
| POST   | `/api/auth/login/`                | Obtain JWT tokens        |
| POST   | `/api/auth/refresh/`              | Refresh access token     |
| GET    | `/api/users/me/`                  | Current user profile     |
| GET    | `/api/users/{id}/`                | User profile             |
| POST   | `/api/users/{id}/follow/`         | Follow a user            |
| POST   | `/api/users/{id}/unfollow/`       | Unfollow a user          |
| GET    | `/api/posts/`                     | Feed (followed users)    |
| POST   | `/api/posts/`                     | Create a post            |
| DELETE | `/api/posts/{id}/`                | Delete own post          |
| POST   | `/api/posts/{id}/like/`           | Like a post              |
| POST   | `/api/posts/{id}/unlike/`         | Unlike a post            |
| POST   | `/api/posts/{id}/comments/`       | Add a comment            |
| DELETE | `/api/posts/{id}/comments/{id}/`  | Delete own comment       |
