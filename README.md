# No Grout About It

Website refresh for a tiling business, with a project gallery, testimonials and Sanity CMS so the owner can update projects and images themselves.

**Live:** [nogroutaboutit.netlify.app](https://nogroutaboutit.netlify.app) · **Built:** September 2025 · Freelance client project

## Features
- Project gallery with images, dates and details, fetched on the server from Sanity
- Testimonials carousel (Embla)
- Scroll and motion effects (GSAP, Anime.js, Lenis)
- Embedded Sanity Studio (`sanity/`, `sanity.config.ts`) for the owner's content
- Responsive layout

## Tech stack
Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 4, Sanity (next-sanity), Embla Carousel, GSAP, Anime.js, Lenis, Netlify.

## My role
I designed and built the whole site and set up the CMS.

## Running locally
```bash
npm install
npm run dev     # http://localhost:3000
```
Needs your own Sanity project ID and dataset in `.env.local` (not included in the repo).
