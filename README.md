# Smile Maker

![Smile Maker cover](docs/cover.png)

**Live:** https://smile-maker-store.vercel.app

Bilingual (English/Arabic) e-commerce store for a beauty-devices brand.

## Stack

- **Frontend:** React 19, TanStack Router, TypeScript, Tailwind CSS 4
- **Backend:** Express 5, MongoDB, Zod validation, JWT auth, Helmet, rate limiting
- **Media:** images stored in MongoDB, Cloudinary optional
- **Deploy:** Vercel, or a single Linux VPS with Docker + Nginx + HTTPS (see [DEPLOY.md](DEPLOY.md))

## Run locally

```bash
npm install
npm run dev   # API (tsx watch) and Vite dev server together
```
