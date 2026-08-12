# web3.github.io

A minimal web3 landing page with a reproducible Alloy development environment.

## Run locally

Start the site with Docker Compose:

```sh
docker compose -f docker-compose.alloy.yaml up -d
```

The frontend is available at `http://localhost:3000` and reports container health at `/healthz`.
