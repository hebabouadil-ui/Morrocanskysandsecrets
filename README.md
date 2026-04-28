# Morocco Skies & Secrets

A modern, responsive landing page for a Marrakech-based hot air balloon and travel agency. Built with **pure HTML, CSS and vanilla JavaScript** — no frameworks, no build step.

![hero](https://images.unsplash.com/photo-1507608616759-54f48f0af0ee?w=1200&q=80)

## ✨ Features

- **Cinematic hero** — auto-rotating slideshow of hot air balloons over Morocco
- **Custom logo** — inline SVG (balloon inside a Moorish horseshoe arch)
- **Three feature cards** — Hot Air Ballooning · City Circuits · The Rogue Gallery
- **Balloon flights catalog** — Classic, Private, Balloon + Agafay
- **City circuits** — 6 multi-day journeys with city/duration filters
- **Rogue Gallery** — bento-style image grid
- **About section** with trust pillars
- **Booking form** with native validation and submit confirmation
- **Contact section** with phone, email, WhatsApp and embedded Marrakech map
- **EN / FR language toggle** with localStorage persistence
- **Floating WhatsApp** button
- **SEO meta tags** + favicon
- **Image fallbacks** — if any photo fails, a branded SVG placeholder shows
- **Fully responsive** down to 360px
- **Reduced-motion support** for accessibility

## 📁 Project structure

```
morocco-skies-and-secrets/
├── index.html        ← All sections, semantic markup
├── style.css         ← Single stylesheet (~25 KB)
├── script.js         ← Vanilla JS, no dependencies
├── favicon.svg       ← Brand favicon
├── README.md         ← This file
└── .gitignore
```

## 🚀 Deploy on GitHub Pages (3 minutes)

### Step 1 — Create the repository

1. Go to https://github.com/new
2. Name it `morocco-skies-and-secrets` (or whatever you like)
3. Set it to **Public**
4. **Don't** initialize with a README (we already have one)
5. Click **Create repository**

### Step 2 — Push the code

Open a terminal in the folder containing these files and run:

```bash
git init
git add .
git commit -m "Initial commit — Morocco Skies & Secrets"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/morocco-skies-and-secrets.git
git push -u origin main
```

> Replace `YOUR_USERNAME` with your actual GitHub username.

### Step 3 — Enable GitHub Pages

1. Go to your repo's **Settings** → **Pages** (left sidebar)
2. Under **Source**, choose **Deploy from a branch**
3. Branch: **main**, folder: **/ (root)**
4. Click **Save**

After ~30 seconds, your site will be live at:

```
https://YOUR_USERNAME.github.io/morocco-skies-and-secrets/
```

### Even faster — drag-and-drop deployment

You can also drop this entire folder onto:

- **Netlify Drop** → https://app.netlify.com/drop (instant, gives you a `*.netlify.app` URL)
- **Vercel** → https://vercel.com/new
- **Cloudflare Pages** → https://pages.cloudflare.com

## ✏️ Customization

### Change the phone, email, or WhatsApp number

Search and replace these strings across all three files:

| Placeholder | Replace with |
|---|---|
| `+212 6 12 34 56 78` | Your actual phone |
| `212612345678` (in `wa.me` and `tel:` links) | Same number, no spaces or `+` |
| `contact@moroccoskies.com` | Your email |
| `Avenue Mohammed V, Marrakech 40000` | Your address |

### Change the Google Maps embed

In `index.html`, find the `<iframe>` inside the contact section and replace its `src` with the embed URL of your actual office (Google Maps → Share → Embed a map).

### Connect the booking form to your inbox

The form currently shows a frontend confirmation. To actually receive submissions, sign up for one of these (free tiers available, zero backend code needed):

- **Formspree** → https://formspree.io — replace the `<form>` action with your endpoint
- **EmailJS** → https://www.emailjs.com — works fully client-side
- **Web3Forms** → https://web3forms.com — free, simple

Example with Formspree (in `index.html`, change the form opening tag):

```html
<form class="booking__form" id="bookingForm" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

Then in `script.js`, replace the `setTimeout` block in section 6 with a real `fetch()` call.

### Change the colors

Edit the CSS variables at the top of `style.css`:

```css
:root{
  --navy-900: #0c1a2e;   /* nav background */
  --gold:     #d8b260;   /* logo + CTA */
  --terracotta: #c8694a; /* hero footer band */
  --cream:    #fbf6ee;
}
```

### Replace the images

All images use Unsplash CDN URLs. To use your own photos:

1. Create an `images/` folder
2. Add your photos (e.g. `images/hero-1.jpg`, `images/balloon-classic.jpg`)
3. In `index.html`, replace the Unsplash URLs with relative paths (e.g. `images/hero-1.jpg`)

## 🛠️ Local development

No build step needed. Either:

- Just double-click `index.html` to open it in your browser, **or**
- Run a tiny dev server for live reload:

```bash
# Python 3
python3 -m http.server 8000

# Node (with npx)
npx serve .
```

Then open http://localhost:8000

## 📝 License

MIT — feel free to use this as a starting point for your own travel agency.

## 🙏 Credits

- Photos from [Unsplash](https://unsplash.com) (free license)
- Fonts: [Cormorant Garamond](https://fonts.google.com/specimen/Cormorant+Garamond) and [Montserrat](https://fonts.google.com/specimen/Montserrat) from Google Fonts
- Designed and built for Morocco Skies & Secrets — Marrakech, Morocco

---

**Need help?** Open an issue on GitHub or contact the developer.
