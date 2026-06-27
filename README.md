# Kittygram

Kittygram is a Django REST Framework and React application packaged as four
Docker services: PostgreSQL, backend, frontend build container, and Nginx
gateway.

## Local launch

Copy `.env.example` to `.env`, replace the example secrets, and run:

```bash
docker compose up -d --build
docker compose exec backend python manage.py migrate
docker compose exec backend python manage.py collectstatic --noinput
docker compose exec backend sh -c \
  'mkdir -p /backend_static/static && cp -r /app/collected_static/. /backend_static/static/'
```

The application is available at `http://localhost:9000` by default. Change
`GATEWAY_PORT` in `.env` if port 9000 is occupied.

Stop the application without deleting database and media volumes:

```bash
docker compose down
```

## CI/CD configuration

The workflow in `.github/workflows/main.yml` runs on pushes to `main`. It
checks the backend style, runs backend/infrastructure and frontend tests,
publishes all three application images, deploys them, runs post-deploy tests,
and sends a Telegram notification.

Create these GitHub Actions secrets:

- `DOCKER_USERNAME` and `DOCKER_PASSWORD` — Docker Hub credentials;
- `HOST`, `USER`, `SSH_KEY`, and optionally `SSH_PASSPHRASE` — deployment SSH
  credentials;
- `ENV_FILE` — multiline production environment file based on `.env.example`
  (the workflow adds `DOCKERHUB_USERNAME` automatically);
- `TELEGRAM_TO` and `TELEGRAM_TOKEN` — Telegram chat and bot credentials.

Create `~/kittygram` on the server and make sure the SSH user can run Docker.
Fill `tests.yml` with the real GitHub owner, public Kittygram URL, and Docker
Hub username before enabling the workflow.

The production Compose file intentionally contains no `build` directives: it
pulls the images produced by GitHub Actions.
