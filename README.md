# Victer Hugo Basurco — Author Website

Official website for **Victer Hugo Basurco**, a debut thriller novelist.

🔗 **Live site:** https://victerhugobasurcobooks.com

![Victer Hugo Basurco author website](screenshot.png)

## Built with
Next.js 15 · TypeScript · Tailwind CSS · EmailJS · Vercel

## The challenge
The brief arrived incomplete: one cover image for three books, and half the links (retailers, events, socials) still blank. Instead of hard-coding pages around missing content, I built **rules instead of pages**: the site adapts to whatever content exists.

## What I built
- A **content-driven data layer**: all books, links and events live in one file, so new content drops in without touching layout code
- **Graceful degradation**: missing artwork falls back cleanly, unconfirmed links hide themselves, and past events are handled automatically
- **13 statically prerendered routes** for fast loading and strong SEO
- **Light and dark themes** that meet WCAG AA contrast standards
- **Contact and enquiry forms** powered by EmailJS, with no backend needed
- Deployed on **Vercel** with a custom domain and HTTPS

## Run locally
```bash
npm install
npm run dev
```
