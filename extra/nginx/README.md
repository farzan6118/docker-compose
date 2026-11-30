# Nginx reverse proxy

Runs Nginx as `nginx-gateway` and publishes container port 80 on host port 8888. The image is `nginx:stable-alpine3.24`.

## Requirements

- Docker Desktop with Linux containers enabled. On Windows 10, Docker Desktop can use the WSL 2 backend (on supported Windows versions) or Hyper-V backend. Nginx is a Linux container, so Windows containers mode will not work.
- An external Docker network named `shared_network`.
- The Keycloak and Mattermost containers must also be attached to `shared_network` and be resolvable there as `keycloak` and `mattermost`.

Create the shared network once if it does not already exist:

```powershell
docker network create shared_network
```

The proxy configuration is in `extra/nginx/nginx/nginx.conf` and is mounted read-only into the container.

## Run

From this directory:

```powershell
docker compose config
docker compose up -d
docker compose logs -f nginx
```

Open `http://localhost:8888/auth/` for Keycloak or `http://localhost:8888/mattermost/` for Mattermost. These routes only work when the upstream services are running on the shared network. The Nginx configuration strips the `/auth/` and `/mattermost/` prefixes before forwarding requests; configure the upstream applications for those public paths where required.

Stop the proxy with `docker compose down`.
