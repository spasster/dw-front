# dw-front

Web frontend for DrainWalk: landing page, pricing, FAQ, legal documents, user profile and subscription purchase. The API is [spasster/dw-backend](https://github.com/spasster/dw-backend).

## Features

- Landing page with feature sections (Combat, Visuals, Movement), reviews slider and FAQ.
- Registration and login popups, JWT stored on the client, automatic token refresh on a 401 response.
- Profile page (`/profiles/:username`): account data, HWID, launches and playtime, key activation, password change, referral block.
- Pricing: plans for a month (199 ₽), three months (299 ₽) and a year (499 ₽), purchase popup.
- Documents pages: privacy policy, rules of use, terms of service.
- Interface translations with vue-i18n.

## Tech stack

Vue 3, TypeScript, Vite, Pinia, Vue Router, Tailwind CSS, Axios, vue-i18n, Docker with Nginx, GitHub Actions.

## Getting started

```sh
npm install
npm run dev          # dev server, API at http://127.0.0.1:8000/api/v1/
npm run build        # type check (vue-tsc) and production build
npm run preview
```

The API base URL is set by `VITE_APP_API_URL` in `.env.development` and `.env.production`. Run [dw-backend](https://github.com/spasster/dw-backend) locally for the development setup.

The `Dockerfile` builds the app with Node and serves `dist` with Nginx (`nginx.conf` falls back to `index.html` for client-side routes). The workflow `.github/workflows/docker-image.yml` builds the image and pushes it to Docker Hub on every push and pull request to `main`.

## Project structure

```
src/
  components/   Navbar, Title, Adventages, Buy, Faq, Profile, Reviews, AuthPopups, Docs
  views/        MainView, ProfileView, FaqView, DocumentView
  stores/       Pinia stores (UserStore, SubStore)
  services/     ApiService (Axios client), AuthService
  router/       routes
  i18n.ts       translations
```
