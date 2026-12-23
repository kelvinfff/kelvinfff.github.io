# kelvinfernandes.me — Personal Portfolio

Personal portfolio website built with **Astro**, automatically deployed via **GitHub Actions** to `kelvinfernandes.me`.

## Tech Stack

| Layer | Tool |
|---|---|
| Framework | [Astro](https://astro.build) |
| Styling | CSS Custom Properties (dark theme) |
| Deployment | GitHub Pages + GitHub Actions |
| Containerization | Docker / Docker Compose + nginx |

## Quick Start

```bash
# Install dependencies
npm install

# Development server (localhost:4321)
npm run dev

# Production build
npm run build

# Preview production build
npm run preview
```

## Docker

Build and run the site locally with Docker Compose:

```bash
# Production build served via nginx (localhost:8080)
docker compose up prod

# Development with hot-reload (localhost:4321)
docker compose up dev
```

## CI/CD

Every push to `main` triggers a GitHub Actions workflow (`.github/workflows/deploy.yml`) that:

1. Installs dependencies
2. Runs `astro build`
3. Uploads the `dist/` folder as a Pages artifact
4. Deploys to GitHub Pages

## Adding Projects

Open `src/components/Projects.astro` and add an entry to the `projects` array (or `labs` for smaller repositories):

```ts
{
  title: "Your Project",
  category: "DevOps · Orchestration",
  description: "Brief description",
  icon: "🚀",
  tags: ["Tech1", "Tech2"],
  links: [
    { label: "Live Demo ↗", url: "https://example.com", primary: true },
    { label: "GitHub ↗", url: "https://github.com/kelvinfff/your-repo" },
  ],
}
```

## License

MIT
