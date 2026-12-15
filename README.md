# Cadmus AncLa

Backend for the Cadmus AncLa project.

## Docker Image

- `vedph2020/cadmus-ancla-api`

🐋 Before creating Docker images, ensure you have a buildx builder instance running that supports multi-arch:

```sh
docker buildx create --use --name multi-arch-builder || docker buildx use multi-arch-builder
docker buildx inspect --bootstrap
```

Command:

```sh
docker buildx build --platform linux/amd64,linux/arm64 -t vedph2020/cadmus-ancla-api:0.0.1 -t vedph2020/cadmus-ancla-api:latest --push .
```

(replace with the current version).
