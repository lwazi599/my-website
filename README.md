# MUT ICT Department Website

A modern, mobile-responsive website for the **Mangosuthu University of Technology** Department of Information & Communication Technology.

## Features

- **MUT branding** — Green and gold brand colors, official logo
- **Dark theme** — Digital network background with high-contrast light text
- **Inter font** — Clean, readable typography for excellent visibility
- **Responsive design** — Mobile-first, works on all screen sizes
- **Accessible** — Skip link, ARIA labels, sufficient color contrast, alt text on images
- **Clean navigation** — Home, Programs, Admissions, News, Contact (no duplicates)
- **Concise content** — Headings and bullet lists; minimal text
- **Easy to update** — CSS variables for colors, semantic HTML5

## Structure

```
mut-ict-website/
├── index.html      # Home (hero, about, programs overview)
├── programs.html   # ICT programs
├── admissions.html # Apply, requirements, fees
├── news.html       # News and updates
├── contact.html    # Contact details
├── css/
│   └── styles.css  # Main stylesheet
├── js/
│   └── main.js     # Mobile menu toggle
└── images/
    └── background.png  # ICT network background (dark theme)
```

## Customization

### Brand colors
Edit CSS variables in `css/styles.css`:

```css
:root {
  --mut-green: #0d5c2e;
  --mut-green-dark: #084422;
  --mut-gold: #c9a227;
}
```

### Background image
The site uses `images/background.png` as the ICT network background. To change it, replace this file or update the `url()` in `css/styles.css` (body.dark-theme and .hero).

### Logo
The logo loads from MUT's website. For offline use, download and save to `images/mut-logo.png`, then update the `src` in each HTML file.

## Running locally

Open `index.html` in a browser, or use a local server:

```bash
# Python
python -m http.server 8000

# Node (npx)
npx serve .
```

Then visit `http://localhost:8000`

## Accessibility

- WCAG 2.1 AA contrast ratios
- Skip to main content link
- Focus indicators on interactive elements
- Semantic HTML (header, main, nav, footer, section, article)
