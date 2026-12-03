# ShopKart — E-commerce Store UI

**Web Dev I, Lab Assignment 5 — Capstone: Responsive Website Project**

- **Theme:** E-commerce Store UI
- **Author:** Aarush Sharma, B.Tech CSE, K.R. Mangalam University, Gurugram
- **Technologies:** HTML5 and CSS3 only — no JavaScript

## What it is

A fully structured, responsive online store called ShopKart. Visitors can browse products by category, use the filter sidebar to narrow the list, open a featured product detail with add-to-cart, check deals of the day, and sign up for offers through the contact form.

## Sections implemented

- **Header / Nav** — ShopKart logo, brand name, primary navigation (Home, Shop, Categories, Deals, Contact), a "Skip to main content" link, a product search box and a Cart link.
- **Hero / Banner** — title, short tagline, "Shop Now" and "View Deals" call-to-action buttons, and a hero image with a CSS keyframe fade/slide animation.
- **Shop by Category** — six categories (Electronics, Fashion, Footwear, Accessories, Home, Sports) with product counts.
- **Filter Sidebar** — category, price, brand and rating filters (visual only, no JavaScript), with Apply Filters and Clear All buttons.
- **Product Listing** — eight products in a CSS Grid, each an `<article>` with an image, name, category and brand, star rating, price with old price and discount, and an Add to Cart button: Wireless Headphones ₹2,499, Smart Watch ₹3,999, Running Shoes ₹2,999, Travel Backpack ₹1,799, Sunglasses ₹1,299, Mechanical Keyboard ₹4,499, Bluetooth Speaker ₹1,999, Digital Camera ₹12,999.
- **Product Detail** — featured Wireless Headphones with a large image, rating, price, feature list, quantity and colour selectors, Add to Cart and Buy Now buttons, and a free delivery / returns note.
- **Deals of the Day** — three deal cards (Electronics Fest, Fashion Weekend, Clearance Sale).
- **Sign-up / Contact Form** — full name, email address and message fields, each with an associated `<label>`, `required` attributes and placeholders.
- **Footer** — brand and author details, quick links, contact address, social links (Instagram, X, Facebook) and copyright.

## Layout techniques and breakpoints

- **Semantic HTML:** `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, `<address>`.
- **CSS variables:** colours, fonts and spacing are defined in `:root` in `style.css`.
- **Flexbox:** header, footer, navigation, search form, hero actions and footer layout.
- **CSS Grid:** hero (two columns), category list, shop layout (sidebar + product listing), product cards, product detail, deals grid and sign-up form.
- **Relative units:** `rem`, `%`, `vw` (via the container width), with a root font size of 16px.
- **Breakpoints:**
  - Desktop — `>= 1024px`: full multi-column grids (3-column product grid).
  - Tablet — `<= 1024px`: product grid becomes 2 columns.
  - Tablet — `<= 768px`: grids become single-column, header items stack vertically, hero becomes one column, filter sidebar moves above the product list.
  - Mobile — `<= 480px`: smaller headings and spacing, hero buttons stack full-width.
- **Visual polish:** consistent navy blue / orange palette, Inter from Google Fonts, hover effects and `transition: all 0.25s ease` on cards, buttons, links and form fields, plus one `@keyframes` animation (`heroFade`).

## Accessibility

- Meaningful `alt` text on every image (hero, product photos, featured product).
- `aria-label` on the primary and footer navigation and on the social links.
- Associated `<label>` for every form field.
- Good colour contrast and readable font sizes.

## How to open (local)

Open `index.html` directly in a browser, or serve it locally:

```bash
cd capstone-webdev-lab5
python3 -m http.server 8000
```

Then open http://localhost:8000/ in a browser.

GitHub Pages link (optional, after pushing to GitHub): add the Pages URL here once the repository is published.
