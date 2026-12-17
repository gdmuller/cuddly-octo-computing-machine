# cuddly-octo-computing-machine

A minimal React app built with Vite and deployed to GitHub Pages.

## Run locally

```sh
npm install
npm run dev
```

## Deploy to GitHub Pages

Push to the `main` branch to build and deploy the app with GitHub Actions. In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**.

The Vite build automatically uses the repository name as its base path on GitHub Actions, so project Pages URLs work without extra configuration.
