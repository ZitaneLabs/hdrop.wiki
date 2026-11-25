Run the development stack from the repository root with Docker Compose. Export your `LOCALSTACK_AUTH_TOKEN` for the S3 emulator first.

```sh
docker compose -f docker-compose.dev.yml up --build
```

Open `http://localhost:3000` for the frontend or `http://localhost:8080/status` for the API health check. Compose mounts the frontend source so edits reload in the browser.

To debug the Rust API locally, start just PostgreSQL with `docker compose -f docker-compose.dev.yml up -d --wait postgres`. The native API can use local file storage. See the [backend guide](https://github.com/ZitaneLabs/hdrop/blob/development/backend/hdrop-server/README.md) and the [frontend development instructions](https://github.com/ZitaneLabs/hdrop/blob/development/frontend/README.md#development).
