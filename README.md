# Synteir

The Synteir website, built with Astro.

## Development

Run the local development server:

```sh
npm install
npm run dev
```

Create a production build:

```sh
npm run build
```

## Pages

- `/` — Home
- `/projects/` — Projects
- `/about/` — About
- `/contact/` — Contact

Shared page structure lives in `src/layouts/SiteLayout.astro`; global styles are in `src/styles/global.css`. Update the email and social profile links in the shared layout before publishing.
