# docker-images


```bash
DOCKER_BUILDKIT=1 docker build \
  --progress=plain \
  -t phil997/python:3.12-slim-uv-9.5.0 \
  --file Dockerfile-py312-uv \
  --push .
```

```bash
DOCKER_BUILDKIT=1 docker build \
  --progress=plain \
  -t phil997/python:3.13-slim-uv-9.5.0 \
  --file Dockerfile-py313-uv \
  --push .
```

