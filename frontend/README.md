# Optional Next.js starter

This directory contains a standalone Next.js application defined by `package.json`. Its current `app/page.js` is the default create-next-app starter screen; it does not implement the AI Growth Advisor dashboard served from the repository root by `api.py`. You do not need this project to run the main dashboard.

## Requirements

Install Node.js and npm versions supported by the pinned Next.js dependency. There is no checked-in lockfile.

## Run locally

From this directory:

```bash
npm install
npm run dev
```

Open <http://localhost:3000/>. The page can be edited in `app/page.js`.

Available package scripts are:

```bash
npm run dev
npm run build
npm run start
npm run lint
```

The repository does not define a test script for this frontend.
