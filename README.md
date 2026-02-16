# Basic Portfolio Site

This repo now contains a simple portfolio website (replacing the previous e-commerce setup).

## Run locally (Docker)

```bash
docker compose up -d
```

Then open:

- http://localhost:8080/

## Stop

```bash
docker compose down
```

## Project structure

- `site/index.html` – portfolio page content
- `site/styles.css` – page styles
- `docker-compose.yml` – serves the site with Nginx
