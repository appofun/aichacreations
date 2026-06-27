# Aicha Creation Studio — Website

A premium creative portfolio and digital product landing page for **Aicha Creation Studio**, built as a fully static GitHub Pages site.

## Live Site
- **URL:** https://aichacreations.com
- **Repo:** https://github.com/appofun/aichacreation

---

## What Is This?

A modern personal creative studio and digital product portfolio website.  
Aicha Creation Studio creates premium digital products, educational printables, mobile wallpapers, Samsung theme concepts, icon packs, Canva templates, branding visuals, app UI concepts, and creative resources for teachers, creators, and digital stores.

---

## Files Included

| File | Purpose |
|------|---------|
| `index.html` | Complete landing page — all 11 sections |
| `style.css` | All styles — pastel theme, CSS art, animations, responsive |
| `script.js` | Navbar scroll, hamburger menu, fade-in, form alert, back-to-top |
| `CNAME` | Custom domain for GitHub Pages |
| `README.md` | This file |

---

## Page Sections

1. **Header / Navbar** — Logo, nav links, CTA, hamburger menu
2. **Hero** — Headline, subtitle, CTAs, CSS creative mockup with floating cards
3. **Products** — 6 product category cards
4. **Portfolio** — 8 featured work cards with CSS gradient previews
5. **Digital Stores** — 6 platform cards (Ko-fi, Gumroad, TPT, Behance, Samsung, Google Play)
6. **Services** — 6 creative service cards
7. **Why Choose** — 4 feature cards
8. **Process** — 4-step creative process
9. **CTA** — Call to action section
10. **Contact** — Info cards + contact form
11. **Footer** — Links, copyright, legal

---

## How to Deploy on GitHub Pages

```bash
cd /Users/admin/aichacreation
git init
git add .
git commit -m "Initial commit — Aicha Creation Studio landing page"
gh repo create appofun/aichacreation --public --source=. --remote=origin --push
gh api repos/appofun/aichacreation/pages --method POST \
  --input - <<'EOF'
{"source":{"branch":"main","path":"/"}}
EOF
```

Then enable HTTPS after DNS propagates:
```bash
echo '{"https_enforced":true}' | gh api repos/appofun/aichacreation/pages \
  --method PUT --input -
```

---

## DNS Setup (Namecheap)

Add these records for `aichacreations.com`:

```
A     @    185.199.108.153
A     @    185.199.109.153
A     @    185.199.110.153
A     @    185.199.111.153
CNAME www  appofun.github.io
```

---

## How to Edit

### Change contact email
Search for `contact@aichacreations.com` in `index.html` and `script.js` — replace with your real email.

### Change colors
Edit the CSS custom properties in `style.css` under `:root`:
```css
--pink:   #FF8FB3;   /* main accent */
--purple: #8B5CF6;   /* secondary accent */
--gold:   #F4B942;   /* highlight */
--mint:   #8FE3C2;   /* third accent */
--bg:     #FFF8F3;   /* page background */
```

### Change fonts
Edit the Google Fonts link in `index.html` `<head>` and the font variables in `style.css`.

### Edit portfolio cards
Each portfolio card is in `index.html` inside the `portfolio-grid` div.  
Edit `.pf-title`, `.pf-category`, `.pf-desc`, and the button text.

### Replace CSS placeholders with real product images
Each `.pf-preview` div has a comment above it showing the image tag to use:
```html
<!-- Replace with: <img src="images/your-image.jpg" alt="..." /> -->
<div class="pf-preview pf-preview--1" ...>
```
To use a real image:
1. Put the image in an `images/` folder
2. Replace the inner content of `.pf-preview` with an `<img>` tag
3. Or add `background-image: url('images/your-image.jpg')` as inline style

### Edit service cards
Find the `services-grid` div in `index.html`. Edit the `.sv-title` and `.sv-desc` in each card.

### Edit product category cards
Find the `products-grid` div. Edit `.pc-title` and `.pc-desc` in each card.

### Add Privacy Policy / Terms pages
In the footer, replace `href="#"` on the Privacy Policy and Terms links with real page paths when ready.

### Add real favicon
Uncomment the favicon lines in `<head>` and add your favicon files:
```html
<link rel="icon" href="favicon.ico" />
<link rel="apple-touch-icon" href="apple-touch-icon.png" />
```

---

## Technology Stack

- Pure HTML5 + CSS3 + Vanilla JavaScript
- No frameworks, no build tools, no dependencies
- Google Fonts (Poppins + Inter)
- CSS custom properties for easy theming
- CSS animations (IntersectionObserver fade-in, floating shapes, animated blobs)
- Fully static — works on GitHub Pages, Netlify, or any static host
