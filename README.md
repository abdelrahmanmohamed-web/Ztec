# Ztec

<p align="center">
  <img src="./assets/Screenshot.png" alt="Project Preview" width="100%" />
</p>

<p align="center">
  A full-stack electronics e-commerce storefront built with Next.js 16, React 19, TypeScript, Tailwind CSS v4, and Supabase.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-16.2-000000?style=flat&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-19.2-61DAFB?style=flat&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=flat&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Supabase-SSR_%26_Auth-3FCF8E?style=flat&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Zod-v4-3E67B1?style=flat&logo=zod&logoColor=white" alt="Zod" />
</p>

## Live Demo

[https://ztec-one.vercel.app](https://ztec-one.vercel.app)

## Overview

Ztec is a consumer electronics storefront designed around fast server-rendered product discovery and low-friction ordering across smartphones, headphones, smartwatches, and displays. Built on the Next.js App Router and Supabase, it separates server-side catalog queries from lightweight client interactivity, pairing a persistent cart drawer with a direct WhatsApp checkout workflow tailored for Cash-on-Delivery and local wallet fulfillment.

## Features

- **Server-Driven Catalog & URL-Synced Filtering:** Products and categories are queried server-side from Supabase (`getProducts`, `getCategories`), while category selection, featured-only toggling, and price/date sorting sync directly to URL query parameters via `FiltersBar` and React `useTransition`.
- **Dynamic Product Detail Pages & SEO Metadata:** Slug-based routes (`/products/[slug]`) render multi-image product galleries, stock status indicators, category-mapped feature imagery, related product recommendations, and per-product OpenGraph and Twitter cards via `generateMetadata`.
- **Persistent Slide-Over Cart Drawer:** `CartProvider` manages item additions, quantity decrements, removals, subtotals, and 14% tax calculations with `localStorage` persistence (`minimal_cart`), exposed through a floating `Vaul` drawer (`CartButton`) that automatically closes on route navigation.
- **WhatsApp-Powered Checkout:** `CheckoutForm` and `CheckoutSummary` collect customer shipping details and compile the active cart items and order total into a pre-formatted, URL-encoded WhatsApp message (`wa.me`) for direct order confirmation.
- **Supabase Authentication & Password Recovery:** Email/password login, registration, logout, and PKCE password reset (`/auth/callback` to `/reset/confirm`) are implemented with Next.js Server Actions, Zod schema validation, and React 19 `useActionState`.
- **Storefront & SEO Utilities:** Includes programmatic `robots.ts`, `sitemap.ts`, and `manifest.ts` routes, alongside a categorized FAQ accordion, brand About page, and a contact form backed by a Server Action.

## Tech Stack

### Frontend

- **Next.js 16.2.6** (App Router, Server Components, Server Actions, Turbopack)
- **React 19.2.4** (`cache`, `useActionState`, `useTransition`)
- **TypeScript 5**
- **Tailwind CSS v4** (`@tailwindcss/postcss`, `tw-animate-css`)
- **UI Primitives:** Radix UI, shadcn/ui (`radix-nova` style), Vaul (Drawer), Embla Carousel, `next-themes`
- **Icons & Styling Utilities:** Lucide React, React Icons, `class-variance-authority`, `clsx`, `tailwind-merge`

### Backend & Database

- **Supabase** (`@supabase/supabase-js`, `@supabase/ssr`)
- **PostgreSQL** (`products`, `categories`, `product_images` relational queries)
- **Supabase Auth** (cookie-based SSR sessions and PKCE password recovery)
- **Supabase Storage** (remote product image hosting configured in `next.config.ts`)

### Validation & Forms

- **Zod v4** (Server Action payload validation for auth flows)
- **React Hook Form** & `@hookform/resolvers`

### Quality & Tooling

- **ESLint 9** (`eslint-config-next/core-web-vitals`, `eslint-config-next/typescript`)

## Architecture

```text
Browser / Client Layer
├── Navigation & Filters (URLSearchParams + useTransition)
├── CartProvider (React Context + localStorage "minimal_cart")
│   └── CartButton (Vaul Drawer) & CheckoutForm (WhatsApp wa.me)
└── Auth / Contact Forms (React 19 useActionState)
        │
        ▼
Next.js App Router (app/ + proxy.ts)
├── proxy.ts ──────────► Cookie Session Verification & Route Redirects
├── Server Components ─► app/page.tsx, app/products/*, Header
├── Server Actions ────► features/auth/actions.ts (Zod) & features/contact/action.ts
└── Route Handlers ────► app/auth/callback/route.ts (PKCE Code Exchange)
        │
        ▼
Feature & Data Layer (features/* + lib/supabase/*)
├── React cache() ─────► getCategories(), getFeaturedProducts()
├── Query Services ────► getProducts(filters), getProductDetails(slug)
└── Supabase SSR/Browser Clients
        │
        ▼
Supabase Platform (PostgreSQL • Auth • Storage)
```

### Key Architectural & Performance Decisions

- **Feature-Based Modularization:** Domain logic is organized under `features/` (`auth`, `cart`, `checkout`, `products`, `product-details`, `home`, `about`, `contact`, `faq`) with barrel `index.ts` exports. Route files inside `app/` stay thin, handling only metadata, route params, and delegating rendering to feature entry points.
- **Per-Request Query Deduplication:** `getCategories` (consumed by both the global `Header` navigation menu and the `/products` catalog page) and `getFeaturedProducts` are wrapped in React's `cache()`, preventing duplicate Supabase round-trips within the same server render pass.
- **URL as Single Source of Truth for Catalog Filtering:** Rather than duplicating product lists in client state, `FiltersBar` mutates `URLSearchParams` inside `useTransition`. This keeps filtered views bookmarkable, preserves browser history, and delegates filtering and sorting directly to Supabase on the server.
- **Hydration-Safe Client Cart Persistence:** Because `CartProvider` persists state in `localStorage`, initial reads are deferred to `useEffect` behind an `isHydrated` flag to avoid overwriting saved items on mount, while `CartButton` uses `useHasMounted` to render a matching placeholder until hydration completes.
- **WhatsApp Checkout Over Payment Gateway Integration:** To support Cash-on-Delivery and local mobile wallets without payment processor overhead or mandatory account creation, checkout serializes cart state and shipping fields into a structured WhatsApp message. The trade-off is manual order confirmation and no automated inventory deduction.
- **Cookie-Backed Auth with Server-Side Validation:** All authentication flows validate `FormData` with Zod schemas inside Server Actions before calling Supabase, and `proxy.ts` intercepts requests to refresh session cookies and redirect authenticated users away from `/login` and `/register`.

## Folder Structure

```text
ztec/
├── app/                          # Next.js App Router pages, metadata, and route handlers
│   ├── (auth)/                   # Login, register, and password reset routes
│   ├── about/                    # Brand story page
│   ├── auth/callback/            # Supabase PKCE auth code exchange route
│   ├── checkout/                 # Checkout page
│   ├── contact/                  # Contact page
│   ├── faq/                      # Categorized FAQ page
│   ├── products/                 # Product catalog and dynamic [slug] detail pages
│   ├── layout.tsx                # Root layout, fonts, metadata, Header, CartProvider, Footer
│   ├── manifest.ts               # Web app manifest
│   ├── robots.ts                 # Robots.txt configuration
│   └── sitemap.ts                # Dynamic sitemap generation
├── assets/                       # Repository media (README preview screenshot)
├── components/
│   ├── shared/                   # Header, Footer, Logo, Product Card, shared hooks & types
│   └── ui/                       # shadcn/ui & Radix primitives (Accordion, Drawer, Sheet, etc.)
├── features/                     # Feature-sliced domain modules
│   ├── about/                    # About page sections
│   ├── auth/                     # Auth forms, UserMenu, and Zod-validated Server Actions
│   ├── cart/                     # CartProvider, CartContext, useCart hook, and CartButton drawer
│   ├── checkout/                 # CheckoutMain, CheckoutSummary, and WhatsApp CheckoutForm
│   ├── contact/                  # Contact form, info cards, and Server Action
│   ├── faq/                      # FAQ accordion data and layout
│   ├── home/                     # Hero, featured products query, and category bento grid
│   ├── product-details/          # Gallery, info accordion, feature highlights, and related items
│   └── products/                 # Catalog grid, FiltersBar, and Supabase query services
├── lib/
│   ├── supabase/                 # Browser and SSR cookie-aware Supabase clients
│   └── utils.ts                  # Tailwind class merging helper (cn)
├── mokdata/                      # Static customer review fixtures (customers.json)
├── public/                       # Local category, product, and brand imagery
├── next.config.ts                # Turbopack root and Supabase Storage image remotePatterns
└── proxy.ts                      # Supabase session cookie handling and route protection
```

## Roadmap

- **User Profile & Order History:** Build the `/profile` and `/user` account views referenced by `proxy.ts` and `UserMenu`, and persist submitted orders in Supabase.
- **Contact Email Delivery:** Connect `features/contact/action.ts` to a transactional email provider (currently returns a success state without dispatching mail).
- **Customer Reviews Integration:** Wire up live product reviews in Supabase (currently seeded as static fixtures in `mokdata/customers.json`).
- **Full-Text Search & Dedicated Cart Route:** Add keyword search to the catalog filter bar and align the `/cart` back-link in `CheckoutMain` with a dedicated cart page or drawer trigger.

## Environment Variables

Create a `.env.local` file in the project root with the following variables:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

## Getting Started

1. **Clone the repository:**

```bash
git clone [https://github.com/abdelrahmanmohamed-web/Ztec.git](https://github.com/abdelrahmanmohamed-web/Ztec.git)
cd Ztec
```

2. **Install dependencies:**

```bash
npm install
```

3. **Configure environment variables:**

Create a `.env.local` file using the keys listed in [Environment Variables](#environment-variables).

4. **Start the development server:**

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Useful Scripts

| Script | Command | Description |
| :--- | :--- | :--- |
| `dev` | `npm run dev` | Starts the Next.js development server |
| `build` | `npm run build` | Creates an optimized production build |
| `start` | `npm run start` | Runs the compiled production server |
| `lint` | `npm run lint` | Runs ESLint across the codebase |

## Author

**Abdelrhman Mohamed** — Full-Stack Developer

- Portfolio: [https://abdelrhman.online](https://abdelrhman.online)
- GitHub: [https://github.com/abdelrahmanmohamed-web](https://github.com/abdelrahmanmohamed-web)
- LinkedIn: [https://www.linkedin.com/in/abdelrhman-mohammad-683632337](https://www.linkedin.com/in/abdelrhman-mohammad-683632337)