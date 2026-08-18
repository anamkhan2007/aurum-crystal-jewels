# AURUM Crystal Jewels

Elegant, responsive e-commerce storefront for fine women's jewellery — built with React, TypeScript, Tailwind CSS & Vite.

A modern jewellery shopping experience featuring an animated hero section, curated category showcase, filterable product catalogue, quick-view modal, and a persistent shopping cart — all wrapped in a fast, production-ready front end.

## ✨ Features

- **Curated Category Showcase** — browse by Rings, Necklaces, Earrings, Bangles & Chains
- **Filterable Product Catalogue** — live search, category chips, price range and sorting (featured, price, rating)
- **Quick View Modal** — preview any piece without leaving the grid
- **Shopping Cart Drawer** — add, update and remove items with a smooth slide-in cart
- **Fully Responsive** — optimised layout and imagery across mobile, tablet and desktop
- **Polished Micro-interactions** — scroll reveals, hover states and Ken Burns hero animation
- **Optimised Imagery** — compressed WebP product photography for fast load times

## 🛠 Tech Stack

- **React** + **TypeScript**
- **Vite** — build tooling & dev server
- **Tailwind CSS** — utility-first styling
- **Context API** — cart state management

## 🚀 Getting Started

```bash
# Install dependencies
npm install

# Start local dev server
npm run dev

# Build for production
npm run build

# Preview the production build
npm run preview
```

The production build is generated in the `dist/` folder, ready to deploy to any static host (Netlify, Vercel, GitHub Pages, etc.).

## 📁 Project Structure

```
src/
├── sections/       # Page sections (Hero, Shop, Categories, Cart, etc.)
├── context/        # Cart context & state
├── hooks/          # Custom hooks (products, scroll reveal)
├── data/           # Local product catalogue
├── lib/            # Utility functions (currency formatting)
└── types/          # TypeScript type definitions
public/
└── images/         # Product & site imagery
```

## 📄 License

This project is available for personal and commercial use.
