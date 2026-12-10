# React CRUD frontend

This application uses React 18 and Vite.

## Requirements

- Node.js 20.19+ or 22.12+
- npm

## Development

```bash
npm ci
npm run dev
```

## Production build

```bash
npm run build
npm run preview
```

Vite serves the app from `index.html` at the project root. Static files placed in `public/` are copied to the build output root.

The production output is generated in `dist/`. Configure the hosting provider to publish this directory and rewrite application routes to `/index.html` so React Router can handle direct navigation to nested routes.
