# Little Things Studio

**Category:** E-commerce frontend / interactive web application
**Live demo:** <https://littlethings-phi.vercel.app/>
**GitHub:** <https://github.com/dhruvan77/little-things>

> **Demonstration application.** It has no backend, no payment processing and no real orders. Products, prices, reviews and testimonials are fictional. The site states this itself in its FAQ and policy pages.

---

## Overview

Little Things Studio is a frontend-only personalised-gifting storefront. It was built to show a polished shopping experience: rich product presentation, live personalisation previews, scroll-driven animation and a complete cart-to-confirmation flow, all in modern React/Next.js.

The visual direction came from a Google Stitch design export ("Atelier Editorial Luxury"); see the [UI/UX folder](../07%20-%20UI-UX/Little-Things-Studio/README.md) for the design system and screens.

![Little Things home page](../06%20-%20Visual-Assets/Project-Screenshots/Little-Things-Studio/01-home-hero.png)

## Application concept

A gifting studio where every item can be made personal: pick a product, choose how it is engraved or stamped, see the result immediately, and add it to a bag. A separate hamper builder lets the user assemble a gift box.

## Main features and interactions

- **Personalisation Studio**: live preview while the user sets recipient initials/name (15 characters), typography (Royal Serif, Modern Sans, Amour Script, Heritage Emblem), finish (24k matte gold, rose gold, sterling silver, blind engraved), ceramic glaze, decorative design, packaging and an optional gift message.
- **Hamper builder**: choose a box, a card and a wrap, and fill the box up to its capacity.
- **Catalogue**: 30 products in categories such as mugs and tumblers, leather journals, keepsake hampers, wedding favours and keychains, with filtering, search overlay, quick view and wishlist.
- **Cart and checkout**: cart drawer and page, coupon codes, shipping rules, validated checkout form, order confirmation and an order-tracking page (all simulated).
- **"The Unwrapping" home experience**: an intro where a ribbon draws and ties a bow, then a scroll-pinned story in which a gift box opens and products settle into the grid.
- **Motion system**: smooth scrolling, scroll-triggered reveals, parallax, counters, a custom cursor, magnetic buttons, split-text headlines and a preloader.
- **Accessibility and fallbacks**: animations are skipped under `prefers-reduced-motion`; mobile and no-WebGL devices get a CSS gift box instead of the 3D scene.

![Personalisation studio](../06%20-%20Visual-Assets/Project-Screenshots/Little-Things-Studio/02-personalisation-studio.png)

## Technical architecture

![Little Things Studio architecture](../06%20-%20Visual-Assets/Architecture-Diagrams/little-things-architecture.png)

| Layer | Location | What it does |
|---|---|---|
| Data | `src/data/` | 30 product records, categories, personalisation options, site copy, coupons, image configuration |
| State | `src/store/` | Zustand stores for cart, wishlist, UI and last order, persisted to `localStorage` |
| Business logic | `src/lib/` | Pricing, unit price with variants and packaging, cart totals, shipping, coupons |
| UI | `src/components/` | Reusable components (cards, drawers, forms, customiser, hamper builder) |
| Animation | `SmoothScroll`, `PageFX`, `Preloader`, `Cursor`, `Magnetic`, `SplitText`, 3D gift scene | Declarative animation driven by `data-*` attributes |
| Routes | `src/app/` | 17 Next.js App Router pages, including dynamic product, collection and info routes |

Design decisions worth noting:

- **Pricing logic is a pure module**, separate from components: `unitPriceFor`, `couponDiscount` and `totals` take plain inputs and return plain results, so rules like "free shipping above ₹999, ₹99 otherwise, ₹199 express" live in one place.
- **Cart identity** is derived from product, variant, customisation and hamper contents, so two differently engraved copies of one product stay separate line items.
- **Animation ownership is explicit**: GSAP drives elements marked with `data-anim`, `data-stagger`, `data-parallax` and similar attributes; product cards use Motion only, which avoids two libraries fighting over one element.

## Technology stack

Next.js (App Router), React, TypeScript, Tailwind CSS 4, Motion for React, GSAP with ScrollTrigger, Lenis, Zustand, React Hook Form with Zod, Sonner, Lucide. The 3D gift scene uses Three.js through React Three Fiber, loaded dynamically.

## My contribution

I built the application as a demonstration of modern React/Next.js architecture: component design, client-side state management, form validation, animation systems and a reusable data-driven structure. The visual design was prepared separately in Google Stitch and implemented in code.

## Live demo and GitHub

- Live demo: <https://littlethings-phi.vercel.app/>
- Repository: <https://github.com/dhruvan77/little-things>

## Honest project status

- Frontend demonstration only. No orders, payments, inventory, accounts or customer data exist.
- Cart, wishlist and the demo order live in the visitor's own browser storage.
- The repository README notes that product imagery is hotlinked from Stitch-hosted URLs, which may expire; each image has a styled fallback.
- Customer testimonials and the "Jaipur & Mumbai studios" copy are placeholder content for the demo.
- Demo coupon codes (for example `LITTLE10`) exist to exercise the pricing logic.
