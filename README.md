# Slow Clock

A dependency-free, self-contained static compendium for the Forest Creature Adventures.

## Local preview

```sh
cd slow-clock
python3 -m http.server 8080
```

Open `http://localhost:8080`.

## Toys Tailscale deployment

The site is entirely static. Deploy the repository folder to the Toys machine and configure that machine's existing static host to serve this folder as its document root. There is no container, bundled server configuration, build process, or runtime dependency.

For a simple native check on the Toys machine:

```sh
cd slow-clock
python3 -m http.server 8000
```

Visit `http://<tailscale-hostname-or-ip>:8000` from an authorized Tailnet device. The deployed host should serve `index.html`, `robots.txt`, `llms.txt`, and `favicon.svg` from the site root.

## Repository layout

- `index.html` — the live, illustration-led one-page storybook.
- `assets/published/` — approved, optimized artwork used by the live site.
- `assets/workbench/` — original artwork, studies, and experiments not yet promoted.
- `stories/` — the longer narrative and technical source notes behind each adventure.
- `favicon.svg`, `robots.txt`, and `llms.txt` — site identity and crawler context.

There is no build step, package manager, container, or remote font dependency.
