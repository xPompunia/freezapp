# freezapp

Web app for tracking the contents of a shared home fridge/freezer. Products can
be added manually or by scanning a barcode (looked up in OpenFoodFacts);
fridges are shared with household members via QR codes.

## Running

```bash
npm ci
npm run db:migrate
npm run dev -- --experimental-https
```

The barcode scanner uses the camera, which requires a secure context — either
`localhost` or HTTPS (hence `--experimental-https` with self-signed
certificates when serving to other devices). A Docker + nginx setup for
deployment is included (`docker-compose.yml`).

## Tech stack

- Next.js (React, TypeScript)
- SQLite + Drizzle ORM
- Biome, Docker + nginx

## Authors

Alicja Kowalska, Dawid Józwik, Paweł Spychała, Piotr Ratajczak
