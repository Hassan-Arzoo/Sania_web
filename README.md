# Sania Mobile and Electronics — Website

A premium, mobile-first retail website built with Next.js 16, Tailwind CSS v4, Framer Motion and Zustand.

## Getting Started

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Update Your Shop Details

Everything (name, address, phone, WhatsApp number, hours, map, social links, GSTIN) lives in one file:

**`src/lib/shop-config.ts`**

Edit it once and it updates the whole site — navbar, footer, contact page, chatbot answers, WhatsApp links, and the JSON-LD schema used by Google.

> The current values are placeholders. In particular, set a real `mapEmbedUrl` (get an embed link from Google Maps → Share → Embed a map) so the map on Home/About/Contact shows your actual store.

## Admin Panel

Visit `/admin` and log in with the demo password `sania2026` (change this in `src/lib/store.ts`, search for `ADMIN_PASSWORD`).

From there you can manage products/stock, offers, testimonials, the homepage banner, and view/update customer enquiries (including repair bookings, callbacks and contact form submissions). Data is stored in the browser's `localStorage` — there's no backend database, so admin edits are per-device/per-browser, not shared across visitors.

## Product Catalog

Products, categories, brands, services, FAQs and EMI providers are plain TypeScript data in `src/data/`. Edit those files to add real inventory, prices and specs — no database required for a small catalog. Product photography is not included; each product currently renders a gradient placeholder card. Swap in real photos by extending the `Product` type with an `images: string[]` field and updating `ProductArt`.

## What's Real vs. Demo-Level

This is a fully functional frontend with working interactions, not a static mockup — but a few pieces are intentionally simplified since there's no backend/database or paid third-party integrations wired up:

- **AI Chatbot** — rule-based (keyword + intent matching against your real product data), not an LLM. It answers product, price, EMI, offer, warranty, repair and store-info questions, and hands off to WhatsApp when it doesn't know something.
- **Admin panel** — fully interactive CRUD, but persists to `localStorage`, not a real database.
- **EMI providers / "No Cost EMI"** — informational + a working calculator; there's no live integration with Bajaj Finserv/HDB/banks.
- **PWA** — installable with an offline-capable service worker (`public/sw.js`) and manifest; not a native app.
- **Multilingual (EN/Hindi/Urdu)** — navigation, hero and key CTAs are translated via the toggle in the navbar; full product-catalog translation isn't included.
- **Enquiries** ("Track Enquiry", repair bookings, callback requests, contact form) all write to a local enquiry store visible in the admin panel — no email/SMS is actually sent.

## Deployment

Standard Next.js app — deploys to Vercel, Netlify, or any Node host:

```bash
npm run build
npm run start
```

Before going live, update `metadataBase` and the sitemap's `BASE_URL` in `src/app/layout.tsx` / `src/app/sitemap.ts` to your real domain.
