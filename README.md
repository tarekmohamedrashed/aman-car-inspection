# Aman Al Nukhba | Car Inspection Website

Bilingual (Arabic/English) marketing website for a car inspection service in the UAE, built with React, Vite and Tailwind CSS.

**Live demo:** [aman-car-inspection.vercel.app](https://aman-car-inspection.vercel.app)

> This is a portfolio demo copy and is hidden from search engines.

## Screenshots

| English | Arabic (RTL) |
|---|---|
| ![Home (English)](screenshots/home-en.png) | ![Home (Arabic)](screenshots/home-ar.png) |

![Services](screenshots/services.png)

## Features

- Responsive layout for mobile, tablet and desktop
- Arabic and English with a one-click language switch (RTL support)
- Pages: Home, About Us, Services, Contact Us, Terms, and a custom 404 page
- Per-page SEO metadata
- Floating WhatsApp contact button and social media links
- Optimized WebP images

## Tech Stack

- **UI:** React 18, React Router 6
- **Build tool:** Vite 4
- **Styling:** Tailwind CSS 3 (PostCSS, Autoprefixer)
- **Code quality:** ESLint

## Getting Started

**Requirements:** Node.js 18 or newer.

```bash
git clone https://github.com/tarekmohamedrashed/aman-car-inspection.git
cd aman-car-inspection
npm install
npm run dev
```

Open the local URL printed in the terminal.

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Build for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## Project Structure

```
src/
  components/   Reusable components (including SEO)
  context/      Language context (Arabic / English)
  locales/      Translation files (ar.json, en.json)
  pages/        Home, About, Services, Contact, Terms, NotFound
  utils/        SEO data
public/         Static assets and images
```

## Deployment

Includes a `.htaccess` file in `public/` for Apache hosting.

## Author

**Tarek Rashed**, Front-End Developer  
[LinkedIn](https://www.linkedin.com/in/tarek-rashed-3258582aa/) · [GitHub](https://github.com/tarekmohamedrashed)
