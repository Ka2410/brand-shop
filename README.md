# LUX — Egyptian Streetwear Storefront

A bilingual front-end storefront concept for LUX, an Egyptian streetwear brand. The repository contains the public-facing shopping experience, supporting pages, shared styles, product visuals, and client-side interactions.

**Brand domain referenced by the site metadata:** https://lux-eg.com/

## Experience

- Editorial home page with a featured product carousel.
- Shop and product detail pages.
- Shopping bag and wishlist interfaces.
- Account and login screens.
- Checkout flow UI.
- About, blog, contact, and 404 pages.
- English / Arabic presentation.
- Responsive layouts and motion effects.

## Technology

- HTML5 and CSS3.
- Vanilla JavaScript.
- Swiper 11 for carousel interactions.
- Google Fonts for typography.
- Browser storage for client-side interface state.

## Repository structure

```text
.
├── css/             # Shared styles and page-specific styles
├── images/          # Product and campaign media
├── js/
│   ├── app.js       # Storefront state, rendering, and interactions
│   └── animations.js
├── index.html
├── shop.html
├── product.html
├── cart.html
├── checkout.html
├── wishlist.html
├── account.html
├── login.html
├── about.html
├── blog.html
├── contact.html
├── 404.html
└── favicon.svg
```

## Run locally

The site is static and does not require a package installation for a basic preview.

```bash
python -m http.server 8080
```

Open http://localhost:8080.

A connection to the internet is required for the externally hosted Swiper and Google Fonts resources referenced by the pages.

## Production integration boundary

This repository documents the front-end implementation. Before using it for real commerce, independently verify and connect the required production services, including inventory, customer accounts, order creation, payment processing, transactional email, privacy requirements, and server-side validation. A front-end checkout screen alone is not proof that an order or payment is processed securely.

## Deployment

Deploy the repository root to a static host that supports the configured domain. Keep relative asset paths intact. If the production domain or deployment base path changes, update the canonical URL and social metadata consistently across the pages.

## Maintenance

- Keep product prices, stock status, size options, and campaign content synchronized with the actual catalog.
- Validate every checkout and account flow against its real service before launch.
- Keep third-party libraries and fonts attributed to their respective owners.
- Never commit API secrets, payment credentials, customer records, or production exports.
