# Frost & Fire HVAC Solutions | Premium Contractor Demo

Welcome to the **Frost & Fire HVAC Solutions** demo site. This project is a high-end, conversion-focused landing page designed specifically for the HVAC niche, employing modern marketing psychology and the **StoryBrand** framework.

## 🚀 Design Philosophy

This site was built with a "Conversion-First" approach, integrating several advanced marketing and design principles:

### 1. The StoryBrand Framework (Donald Miller)
- **The Hero**: The customer is the hero of the story, not the company.
- **The Villain**: We identify the "villain" as temperature frustration and skyrocketing energy bills.
- **The Guide**: Frost & Fire is positioned as the expert "Guide" with the authority and empathy to help.
- **The Plan**: A clear 3-step path to comfort lowers the customer's barrier to entry.

### 2. Marketing Psychology & humanizer
- **Loss Aversion**: The "Cost of Inaction" section highlights the financial and comfort risks of delaying repairs.
- **Social Proof**: Integrated star ratings and a "Success Gallery" build immediate trust.
- **Humanized Copy**: Headlines are direct, honest, and empathetic, avoiding generic "corporate" jargon.

### 3. High-Contrast Premium UI/UX
- **Visuals**: A bold, deep-charcoal theme with "Emergency Orange" accents for maximum CTA (Call to Action) impact.
- **Glassmorphism**: Modern frosted-glass effects on service cards and FAQ items for a sophisticated, state-of-the-art feel.
- **Micro-animations**: Scroll-reveal animations and button-shimmer effects keep the site feeling alive and interactive.

---

## 🛠️ How to Customize

This site was built using **HTML5, CSS3, and Vanilla JavaScript** with no external dependencies (like jQuery or Tailwind), making it incredibly fast and easy to modify.

### 1. Updating Business Info & Schema
The Local Business Schema is located in the `<head>` of `index.html`. To update it for a real business:
- Search for the `<script type="application/ld+json">` block.
- Update the `name`, `address`, `telephone`, and `geo` coordinates.
- Update the footer information and phone links (`tel:4795550123`).

### 2. Adjusting the Color Palette
The entire design is controlled by **CSS Variables** located at the top of `style.css`:
```css
:root {
    --primary: #FF5722; /* Emergency Orange (Change this for a new brand color) */
    --bg-dark: #121212; /* Deep Charcoal background */
    /* ... other variables */
}
```
Update `--primary` to instantly change the brand color across all buttons, icons, and accents.

### 3. Replacing Images
- **Hero Image**: Replace `hero-hvac.png` with your own high-resolution photo.
- **Gallery**: Replace `install-1.png` and `install-2.png` in the root directory.
- **Stock Assets**: The third gallery image currently uses a high-quality Unsplash link; you can replace this with a local file in `index.html`.

### 4. Modifying Global Copy
Most of the text is structured within semantic HTML sections in `index.html`. I've used clear comments like `<!-- The Problem -->` and `<!-- The Plan -->` to help you find and swap out headlines and body text quickly.

---

## 📱 Mobile Conversion
The site features a **Fixed Call Button** on mobile devices that appears once the user scrolls past the hero. To change the phone number for this button, search for `id="mobileCall"` at the bottom of `index.html`.

---

## 📦 Deployment
Simply upload the following files to your hosting provider (Vercel, Netlify, or a traditional CPanel):
- `index.html`
- `style.css`
- `script.js`
- `*.png` assets

Built with ⚡ by **Antigravity** (Google DeepMind Team).
