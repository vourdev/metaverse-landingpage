# Metaverse Landing Page

Animated landing page for a metaverse product, built with Next.js 13, Tailwind CSS, and Framer Motion.

**Live:** https://metaverse-landingpage-theta.vercel.app

![Preview](public/cover.png)

## Sections

| Section | File |
| --- | --- |
| Navbar | `components/Navbar.jsx` |
| Hero | `sections/Hero.jsx` |
| About | `sections/About.jsx` |
| Explore (world cards) | `sections/Explore.jsx` |
| Get Started | `sections/GetStarted.jsx` |
| What's New | `sections/WhatsNew.jsx` |
| World map | `sections/World.jsx` |
| Insights | `sections/Insights.jsx` |
| Feedback | `sections/Feedback.jsx` |
| Footer | `components/Footer.jsx` |

Card and step content lives in `constants/index.js`. Framer Motion variants (fade, slide, stagger, text) live in `utils/motion.js`.

## Stack

- [Next.js 13](https://nextjs.org/) (Pages Router; entry point `pages/index.js`)
- [React 18](https://react.dev/)
- [Tailwind CSS 3](https://tailwindcss.com/)
- [Framer Motion 7](https://www.framer.com/motion/)
- ESLint with the Airbnb config

## Getting started

Requires Node.js 22.

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Project structure

```
components/   Reusable UI (Navbar, cards, footer, text helpers)
constants/    Static content for cards and steps
pages/        Next.js routes (index page, _app, api/hello)
public/       Images and icons
sections/     Page sections, in render order
styles/       Global CSS and gradient utilities
utils/        Framer Motion variants
app/          Experimental app-dir copy, disabled in next.config.js
starter_repo/ Original starter template, kept for reference
```

## Deployment

Deployed on [Vercel](https://vercel.com/). Pushes to `main` deploy to production.
