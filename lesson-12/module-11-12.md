## Module 11: Website Publicity, Monetization and Analytics

**Goal:** Grow traffic, monetize, and measure performance.

### Ways to grow website traffic

SEO content, social media sharing, backlinks from other sites, email newsletters, paid ads, social sharing, email lists, backlinks, content marketing.

### Integrating Mailchimp email campaign

```html
<form
  action="https://yourdomain.us1.list-manage.com/subscribe/post"
  method="POST"
>
  <input type="email" name="EMAIL" placeholder="Your email" required />
  <button type="submit">Subscribe</button>
</form>
```

### Monetizing a website

Display ads (AdSense), affiliate marketing, sponsored content, selling digital/physical products, subscriptions, memberships.

### Integrating Google AdSense

```html
<script
  async
  src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXX"
></script>
<ins
  class="adsbygoogle"
  style="display:block"
  data-ad-client="ca-pub-XXXXXXXXXX"
  data-ad-slot="1234567890"
></ins>
<script>
  (adsbygoogle = window.adsbygoogle || []).push({});
</script>
```

```html
<form
  action="https://yourdomain.us1.list-manage.com/subscribe/post"
  method="POST"
>
  <input type="email" name="EMAIL" placeholder="Your email" required />
  <button type="submit">Subscribe</button>
</form>
```

```html
<script
  async
  src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXX"
></script>
<ins
  class="adsbygoogle"
  style="display:block"
  data-ad-client="ca-pub-XXXXXXXXXXXXXXX"
  data-ad-slot="1234567890"
  data-ad-format="auto"
></ins>
<script>
  (adsbygoogle = window.adsbygoogle || []).push({});
</script>
```

### Analyzing website performance / Integrating Google Analytics

```html
<script
  async
  src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXX"
></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag() {
    dataLayer.push(arguments);
  }
  gtag("js", new Date());
  gtag("config", "G-XXXXXXX");
</script>
```

```html
<script
  async
  src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXX"
></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag() {
    dataLayer.push(arguments);
  }
  gtag("js", new Date());
  gtag("config", "G-XXXXXXX");
</script>
```

### Understanding components of website performance

- **Sessions**
- **bounce rate**
- **average session duration**
- **conversion rate**
- **traffic source breakdown**

### Classwork

Sketch (in writing) a simple monetization plan for a hypothetical blog: pick 2 monetization methods and justify each in 1–2 sentences.

### Assignment

Analyse a website's performance in Google Analytics (or a provided sample dataset/screenshot) and write a short report covering: audience, top traffic source, bounce rate, acquisition, Behavior and one recommendation to improve it.

### Assignment Answer (Model, using a sample dataset)

> Sample data: 1,200 sessions/month, 68% from organic search, bounce rate 72%, avg session 0:48.
>
> **Findings:** Organic search dominates traffic, meaning SEO is working, but a 72% bounce rate combined with a sub-1-minute average session suggests visitors aren't finding what they expect on landing.
> **Recommendation:** Match landing page headlines more closely to the search queries driving traffic (check the Search Console query report) and add a clear next-step CTA above the fold to reduce bounce.

---

## Module 12: Website Hosting

**Goal:** Learn hosting, domains, and security.

### Hosting your website with GitHub (GitHub Pages)

```
1. Create a GitHub repository named yourusername.github.io
2. Push your site files (index.html, style.css, etc.) to the main branch
3. Go to Settings > Pages > select branch "main" > Save
4. Site is live at https://yourusername.github.io
```

Then enable GitHub Pages in the repo Settings → Pages → deploy from `main` branch.

### Hosting with cPanel

```
1. Log into cPanel
2. File Manager > public_html
3. Upload and extract your site .zip
4. Point domain's nameservers to host, or use "Addon Domains" for extra sites
```

Upload files via File Manager or FTP into `public_html/`, create a MySQL database via "MySQL Databases", and connect your app's config to the provided DB host/user/password.

### Understanding domain name, subdomain, and addon domain

- **Domain**: `example.com`, `mybrand.com`
- **Subdomain**: `blog.example.com`, `blog.mybrand.com` (a section of the same site/hosting)
- **Addon domain**: `myotherbrand.com`, `example2.com` (a completely separate/independent site hosted under the same cPanel account, in its own folder)

### Understanding FTP

FTP (File Transfer Protocol) moves files between your computer and the server. Common clients: FileZilla.

```
Host: ftp.example.com
Username: your-username
Password: your-password
Port: 21
```

Use FileZilla to connect and drag files from local machine to `public_html`.

### Securing your site with SSL

```
cPanel > SSL/TLS Status > AutoSSL > Run AutoSSL
```

Confirm `https://` padlock shows in browser after installation.

Most hosts offer free SSL via Let's Encrypt/AutoSSL in cPanel.

### Assignment: Host your web page on GitHub

Push your landing page to a public repo and share the GitHub Pages URL.

### Classwork

Write out, step by step, how you'd move a static site from a local folder to a live GitHub Pages URL.

### Assignment

Host your web page (the landing page from Module 5's assignment) on GitHub Pages and submit the live link.

```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/username/my-site.git
git push -u origin main
```

```bash
git init
git add .
git commit -m "Initial commit - landing page"
git branch -M main
git remote add origin https://github.com/yourusername/yourusername.github.io.git
git push -u origin main
```

Then enable Pages in repo Settings → Pages → Branch: main → Save.
**Expected result:** Live site at `https://yourusername.github.io` showing the Module 5 landing page.

---
