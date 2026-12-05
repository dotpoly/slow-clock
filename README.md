# Slow Clock

A dependency-free, self-contained static compendium for the Forest Creature Adventures.

## Local preview

```sh
cd slow-clock
python3 -m http.server 8080
```

Open `http://localhost:8080`.

## Toys Tailscale deployment

Slow Clock follows the native release pattern used by `cartheur.ai`: Nginx serves atomic static releases locally on `127.0.0.1:8085`, and Tailscale Serve exposes that route to authorized Tailnet devices. There is no container or application runtime.

The host setup and immediate-publish procedure are in [deploy/deployment.md](deploy/deployment.md). After the one-time host setup, a push to `main` is live within 15 minutes; run `sudo systemctl start slow-clock-update.service` on `toys-server` to publish immediately.

## Repository layout

- `index.html` — the live, illustration-led one-page storybook.
- `assets/published/` — approved, optimized artwork used by the live site.
- `assets/workbench/` — original artwork, studies, and experiments not yet promoted.
- `stories/` — the longer narrative and technical source notes behind each adventure.
- `favicon.svg`, `robots.txt`, and `llms.txt` — site identity and crawler context.

There is no build step, package manager, container, or remote font dependency. That is all.
