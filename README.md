---
title: "ZtecStore"
summary: "A modern, responsive e-commerce storefront built with Next.js, React, TypeScript, and Supabase—focused on clean UI, performance, and maintainable feature-based architecture."
role: "Frontend Developer"
timeline: "Aug 2026"
stack: ["Next.js 16", "React 19", "TypeScript", "Tailwind CSS v4", "Supabase"]
status: "Live"
cover: "/projects/ztecstore.png"
demoUrl: "https://ztec.abdelrhman.online/products"
repoUrl: "https://github.com/imaginary-1374/Ztec/tree/ztec"
---

## Overview

ZtecStore is a responsive e-commerce application focused on clean UI, performance, and maintainable architecture. The project covers the core storefront experience: product browsing, product details pages, category filtering, shopping cart management, authentication flows, and checkout.

## Features

- Product catalog with category filtering and dedicated product details pages
- Shopping cart with quantity updates and tax-inclusive order totals
- Checkout flow
- User authentication (login, registration, and password reset)
- Dark / Light mode with full responsive design
- Feature-based folder structure separating Server Components and Client Components

## Architecture

The application follows a **Feature-Based Design** approach, keeping each domain self-contained with its own components, services, types, and business logic.

```text
app/
components/
features/
├── auth/
├── cart/
├── checkout/
├── home/
├── products/
├── product-details/
└── about/
lib/
public/
