<p align="center">
  <img src="docs/readme-banner.svg" width="100%" alt="LUX streetwear storefront banner" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=600&size=19&duration=2500&pause=900&color=FF8C42&center=true&vCenter=true&width=760&lines=Egyptian+streetwear+concept.;A+visual+storefront+with+shopping+flows.;Product+discovery+meets+editorial+design." alt="Animated LUX tagline" />
</p>

<p align="center">
  <a href="https://lux-eg.com/"><img src="https://img.shields.io/badge/Brand%20Domain-LUX-FF8C42?style=for-the-badge&logo=googlechrome&logoColor=17100b" alt="LUX domain" /></a>
  <a href="https://github.com/Ka2410/brand-shop/actions"><img src="https://img.shields.io/badge/Quality-GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="Quality workflow" /></a>
</p>

<p align="center">
  <img src="images/look-01.png" width="32%" alt="LUX look one product visual" />
  <img src="images/look-02.png" width="32%" alt="LUX look two product visual" />
  <img src="images/look-03.png" width="32%" alt="LUX look three product visual" />
</p>

## ✦ The Concept

LUX is a bilingual streetwear storefront concept built around editorial product presentation, collection browsing, and a familiar shopping journey. The visual system combines bold campaign imagery, dark surfaces, warm orange accents, and responsive layouts.

## 🛍️ Storefront Map

| Area | Experience |
|---|---|
| Home | Featured collection and product discovery |
| Shop | Browse products and categories |
| Product | Review product details and options |
| Bag & Wishlist | Client-side shopping and saved-item interfaces |
| Account | Sign-in and account interface screens |
| Checkout | Checkout flow UI |
| Brand content | About, blog, and contact pages |

<details>
  <summary><strong>Explore the shopper journey</strong></summary>

  ```mermaid
  flowchart TD
      A[Home] --> B[Browse Collection]
      B --> C[Product Detail]
      C --> D[Choose Options]
      D --> E[Bag]
      E --> F[Checkout UI]
  ```

  Bag and wishlist state use browser storage in the current front-end implementation.
</details>

## 🧰 Technology

<p align="center">
  <img src="https://skillicons.dev/icons?i=html,css,js&perline=8" alt="HTML, CSS, JavaScript" />
</p>

- HTML5 and CSS3.
- Vanilla JavaScript for state, rendering, and interactions.
- Swiper 11 for carousel behavior.
- Google Fonts for typography.
- Browser storage for client-side interface state.

## ▶️ Run Locally

```bash
python -m http.server 8080
```

Open http://localhost:8080. An internet connection is required for externally hosted Swiper and Google Fonts resources.

## 🔌 Production Integration Boundary

This repository documents a front-end implementation. Before using it for real commerce, connect and test trusted server-side services for inventory, customer accounts, order creation, payment processing, email, privacy, and server-side validation.

A front-end checkout screen is not proof that a payment or order is securely processed. Never treat browser storage or client-side prices as the source of truth for real orders.

## 🧪 Quality & Maintenance

- Keep product data, prices, sizes, and stock state synchronized with the real catalog.
- Validate account and checkout flows against their actual services.
- Preserve keyboard access, focus visibility, and mobile usability.
- Keep third-party libraries, fonts, and campaign media properly attributed.

<p align="center"><sub>Wear the idea. Build the experience.</sub></p>
