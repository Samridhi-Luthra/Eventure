# Eventure

A responsive front-end stylesheet built on a Bootstrap-compatible grid for an event discovery, hosting, and ticketing web application.

## 🎨 Design System
* **Primary Color:** Teal (`#008080`) — Used for navigation, hero gradients, featured spotlights, and footers.
* **Accent Color:** Salmon (`#fa8072`) — Used for primary CTAs, date highlights, category badges, and pricing.
* **Surface Colors:** Alternating pure white (`#ffffff`) and soft lavender-tinted (`#fbfaff`) sections with subtle borders (`#eeeaf9`).
* **UI Styling:** Pill-shaped action buttons (`border-radius: 25px–40px`), heavily rounded cards (`border-radius: 20px–28px`), and smooth upward hover transitions (`translateY(-5px)`).

## 🧩 Key Components
* **Navigation & Hero (`.navbar`, `.hero-section`):** Teal navbar with login/create pill buttons, paired with a dark-teal gradient hero section featuring key metrics and a framed featured image card.
* **Categories & Event Cards (`.category-card`, `.event-card`):** Interactive grid cards with image overlays for color-coded category tags (`.tag-purple`, `.tag-orange`, `.tag-green`, `.tag-cyan`, `.tag-red`), date boxes, event metadata, and a pricing/registration footer.
* **Featured Spotlight (`.featured-event`):** High-contrast split layout with translucent metadata tiles (`.info-box`) and prominent ticket pricing.
* **Value Props & Conversion (`.why-card`, `.cta-banner`, `.newsletter-box`):** Circular-icon feature cards, a full-width host CTA banner, and a pill-shaped email subscription bar.
* **Footer (`.footer`):** Multi-column layout with quick links, social icon buttons, and a bottom copyright bar.

## 📱 Responsive Breakpoints
* **Tablet (`≤ 991px`):** Scales down display headings (`.hero-title`, `.section-title`) and reduces internal card padding.
* **Mobile (`≤ 575px`):** Stacks the newsletter input and submit button vertically and wraps event card footers for smaller screens.


