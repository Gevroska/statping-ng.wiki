# Docker

Images are published to [GitHub Container Registry](https://github.com/Gevroska/statping-ng/pkgs/container/statping-ng).

- `dev` follows successful builds of the `dev` branch.
- `sha-<full-commit>` identifies one tested commit.
- Version tags and `latest` are published when a new stable release tag is pushed.

## Run with persistent data

```sh
docker run -d --name statping --restart unless-stopped \
  -p 8080:8080 -v statping_data:/app \
  ghcr.io/gevroska/statping-ng:dev
```

Open `http://localhost:8080`. The `/app` volume stores the configuration, logs, and SQLite database.

## Docker Compose

Download the [Compose file](https://raw.githubusercontent.com/Gevroska/statping-ng/dev/docker-compose.yml) or see [Docker Compose](https://github.com/Gevroska/statping-ng/wiki/Docker-Compose) for more examples.

## Publishing

The fork uses [GitHub Actions](https://github.com/Gevroska/statping-ng/actions/workflows/build.yml). See the [publishing instructions](https://github.com/Gevroska/statping-ng/blob/dev/.github/DOCKER_PUBLISHING.md) for the branch, tags, and release process.
