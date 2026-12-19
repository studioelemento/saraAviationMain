# Sara Aviation Institute — Marketing Website

Official public website for **Sara Institute of Aviation & Hospitality**, Bangalore. This repository is the **client delivery** copy hosted on GitHub:

**https://github.com/studioelemento/saraAviationMain**

The site is a fast, responsive single-page application built with React and Vite. Content is bundled in the codebase (static pages and assets). There is **no CMS or admin panel** in this delivery build.

---

## Live site

Production domain (when deployed): **[https://saraaviation.in](https://saraaviation.in)**

---

## Tech stack

| Layer | Technology |
|--------|------------|
| UI | React 19 |
| Routing | React Router 7 |
| Styling | Tailwind CSS 4 |
| Motion | Framer Motion |
| Carousels | Swiper |
| Icons | Lucide React |
| Build tool | Vite 8 |
| Hosting (recommended) | [Vercel](https://vercel.com) |

---

## Requirements

- **Node.js** 20.x or newer (LTS recommended)
- **npm** 10+ (comes with Node)

---

## Getting started

### 1. Clone the repository

```bash
git clone https://github.com/studioelemento/saraAviationMain.git
cd saraAviationMain
```

### 2. Install dependencies

```bash
npm install
```

### 3. Run the development server

```bash
npm run dev
```

Open the URL shown in the terminal (usually **http://localhost:5173**).

### 4. Production build

```bash
npm run build
```

Output is written to the **`dist/`** folder.

### 5. Preview the production build locally

```bash
npm run preview
```

### 6. Lint (optional)

```bash
npm run lint
```

---

## npm scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Start Vite dev server with hot reload |
| `npm run build` | Create optimized production build in `dist/` |
| `npm run preview` | Serve the `dist/` build locally |
| `npm run lint` | Run ESLint on the project |

---

## Routes and pages

| Path | Page |
|------|------|
| `/` | Home |
| `/about` | About |
| `/courses` | Courses & enroll flows |
| `/news` | News & updates |
| `/gallery` | Media gallery |
| `/student-hub` | Student hub |
| `/team` | Team |
| `/careers` | Careers |
| `/contact` | Contact |
| `/ctl` | Commercial pilot training (CTL) landing |
| `/privacy-policy` | Privacy policy |

Unknown paths still show the site shell (navbar/footer). Configure your host for SPA routing (see **Deployment**).

---

## Project structure

```
├── public/              # Static assets (images, logos, video, partner logos)
├── src/
│   ├── components/      # Shared UI (navbar, footer, sections)
│   ├── pages/           # Route-level pages
│   │   ├── home/        # Home page sections
│   │   └── ctl/         # CTL program page
│   ├── App.jsx          # Routes and layout
│   └── main.jsx         # React entry
├── index.html           # HTML shell
├── vercel.json          # SPA rewrite rules for Vercel
├── vite.config.js       # Vite + React + Tailwind
└── package.json
```

---

## Deployment (Vercel)

This project includes **`vercel.json`** so client-side routes work on refresh (all paths rewrite to `index.html`).

1. Import the GitHub repo **studioelemento/saraAviationMain** in Vercel.
2. Set **Production Branch** to **`main`**.
3. Framework preset: **Vite** (or leave auto-detect).
4. Build command: `npm run build`
5. Output directory: `dist`
6. Install command: `npm install`

No environment variables are required for this delivery build.

### Other hosts

For Netlify, Cloudflare Pages, or static S3 + CDN, use the same build output (`dist`) and add a **fallback to `index.html`** for all routes (SPA mode).

---

## Git remotes (for your team)

If you maintain a separate internal repo and push client snapshots to this repo:

```bash
git remote add client-main https://github.com/studioelemento/saraAviationMain.git
git push client-main main:main
```

This delivery repository is intended to keep **`main` only** for the client handoff.

---

## Repository notes

- **Branch:** `main`
- **Delivery snapshot:** July 2026 client build (marketing site only)
- **Internal development** may continue in other repositories under Studio Elemento; this repo is the clean client-facing copy.

---

## Support and development

**Developed and managed by [Studio Elemento](https://studioelemento.com).**

For updates, hosting, or feature work (e.g. CMS, SEO tooling, admin), contact your Studio Elemento project lead.

---

## License

Proprietary — © Sara Aviation Academy / Sara Institute of Aviation & Hospitality. All rights reserved unless otherwise agreed in writing.