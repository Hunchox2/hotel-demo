## Module 10: Website Optimisation

**Goal:** Basics of SEO and improving search visibility.

### What is website optimisation

Making a site faster, more discoverable, and more usable — covering speed, SEO, and mobile-friendliness.
Improving speed, findability (SEO), and usability so more visitors arrive and convert.

### Optimising for social media (Open Graph tags)

```html
<meta property="og:title" content="My Page Title" />
<meta property="og:description" content="A short description for shares." />
<meta property="og:image" content="https://example.com/preview.jpg" />
```

```html
<meta property="og:title" content="Sunrise Hotel Umuahia" />
<meta
  property="og:description"
  content="Comfortable stays in the heart of Umuahia."
/>
<meta property="og:image" content="https://example.com/images/hotel.jpg" />
<meta property="og:url" content="https://example.com" />
```

### Search Engine Optimisation (SEO) basics

```html
<title>Affordable Web Design in Umuahia | MyBrand</title>
<meta
  name="description"
  content="MyBrand builds fast, affordable websites for Nigerian businesses."
/>
<h1>Affordable Web Design in Umuahia</h1>
```

```html
<title>Sunrise Hotel Umuahia | Affordable Rooms & Suites</title>
<meta
  name="description"
  content="Book comfortable rooms at Sunrise Hotel, Umuahia. Free WiFi, breakfast included, 24/7 support."
/>
<link rel="canonical" href="https://example.com/" />
```

- Use one `<h1>` per page.
- Use descriptive, keyword-relevant alt text on images.
- Use semantic tags (`<header>`, `<main>`, `<article>`).
- Build a clean URL structure (`/rooms/deluxe` not `/page?id=42`).

### Page speed optimisation

- Compress images (WebP)
- Lazy-load images: `<img loading="lazy" src="...">`.

```html
<img src="hero.webp" alt="Hero" loading="lazy" />
```

- Minify CSS/JS.
- Use a CDN for static assets.
- Avoid render-blocking scripts (add `defer` to `<script>` tags).

### Optimising for mobile devices

- Use `<meta name="viewport" content="width=device-width, initial-scale=1.0">`, touch-friendly tap targets (min 44px), avoid fixed-width layouts.

### Page Speed Insight

- Test any URL at https://pagespeed.web.dev — it scores performance, accessibility, best practices, and SEO, and lists specific fixes.
- Run https://pagespeed.web.dev/ against your URL; address flagged issues (render-blocking resources, unoptimized images, layout shift).

### Classwork

Run any live website through PageSpeed Insights and list its top 3 flagged issues.

### Assignment

Analyse a website, suggest improvements, and create your personal website incorporating those SEO/speed lessons (title tag, meta description, one H1, lazy-loaded images, mobile viewport meta tag).

### Assignment Answer (Model personal site excerpt)

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Victory Nwachukwu | IT Professional & Software Builder</title>
    <meta
      name="description"
      content="Portfolio of Victory Nwachukwu — web developer and software builder based in Umuahia, Nigeria."
    />
    <meta property="og:title" content="Victory Nwachukwu | Portfolio" />
    <meta property="og:image" content="profile.webp" />
  </head>
  <body>
    <header><h1>Victory Nwachukwu — IT Professional</h1></header>
    <main>
      <img
        src="project1.webp"
        alt="FinSmart Wallet project screenshot"
        loading="lazy"
      />
      <p>Building fintech solutions for the Nigerian market.</p>
    </main>
  </body>
</html>
```
