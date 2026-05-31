# A&K Wellness Consultants — Website

Premium wellness consultancy website built with pure HTML5, CSS3, and Vanilla JavaScript. GitHub Pages compatible, fully responsive, no backend required.

---

## 📁 Folder Structure

```
ak-wellness/
├── index.html          ← Main website file
├── style.css           ← Complete stylesheet
├── script.js           ← All interactive JS
└── README.md           ← This file
```

---

## 🚀 GitHub Pages Deployment (Step by Step)

### Step 1 — Create a GitHub Repository

1. Go to [github.com](https://github.com) and sign in.
2. Click the **+** icon (top-right) → **New repository**.
3. Name it: `ak-wellness` (or any name you prefer).
4. Set visibility to **Public** (required for free GitHub Pages).
5. Click **Create repository**.

---

### Step 2 — Upload Your Files

**Option A — Via GitHub Web Interface (easiest):**

1. Open your new repository on GitHub.
2. Click **Add file** → **Upload files**.
3. Drag and drop all three files:
   - `index.html`
   - `style.css`
   - `script.js`
4. Scroll down, add a commit message like `Initial website upload`.
5. Click **Commit changes**.

**Option B — Via Git CLI:**

```bash
# In the folder containing your website files:
git init
git add .
git commit -m "Initial commit: A&K Wellness website"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/ak-wellness.git
git push -u origin main
```

---

### Step 3 — Enable GitHub Pages

1. In your repository, click **Settings** (top tab).
2. In the left sidebar, click **Pages**.
3. Under **Source**, select **Deploy from a branch**.
4. Under **Branch**, choose `main` and folder `/root`.
5. Click **Save**.

GitHub will build and deploy your site. This takes **1–3 minutes**.

---

### Step 4 — Access Your Live Website

Your site will be available at:

```
https://YOUR_USERNAME.github.io/ak-wellness/
```

GitHub shows the URL in **Settings → Pages** once it's live.

---

## ⚙️ Post-Deployment Customisation

### 1. Formspree Contact Form
To make the contact form functional:

1. Go to [formspree.io](https://formspree.io) and create a free account.
2. Create a new form and copy your Form ID (looks like: `xpzgkrqv`).
3. In `index.html`, find this line:
   ```html
   action="https://formspree.io/f/YOUR_FORM_ID"
   ```
4. Replace `YOUR_FORM_ID` with your actual Formspree ID.

### 2. WhatsApp Button
In `index.html`, find:
```html
href="https://wa.me/919999999999"
```
Replace `919999999999` with your actual WhatsApp number (country code + number, no spaces or dashes).

### 3. Email Address
Search for `info@akwellnessconsultants.com` in `index.html` and replace with your actual email.

### 4. Social Media Links
Find the `<a href="#">` tags near the social icons and replace `#` with your actual profile URLs.

### 5. Custom Domain (Optional)
To use your own domain (e.g., `www.akwellness.com`):
1. In **Settings → Pages**, click **Add a custom domain**.
2. Enter your domain and click **Save**.
3. In your domain registrar's DNS settings, add a CNAME record pointing to `YOUR_USERNAME.github.io`.

---

## 🌐 SEO Checklist

Before going live, update these in `index.html`:

- `<meta name="description">` — Update with your real description.
- `<meta property="og:title">` — Open Graph title for social sharing.
- `<meta property="og:description">` — Social sharing description.
- `<title>` tag — Browser tab title.
- `<meta property="og:image">` — Add a preview image URL for social sharing.

---

## 🧩 Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Semantic page structure |
| CSS3 | Styling, animations, responsive layout |
| Vanilla JavaScript | Interactivity (no frameworks) |
| Google Fonts | Playfair Display + Poppins |
| Lucide Icons | Lightweight icon set via CDN |
| Formspree | Contact form backend |
| GitHub Pages | Free hosting |

---

## 📱 Browser & Device Support

- ✅ Chrome, Firefox, Safari, Edge (latest)
- ✅ iOS Safari (iPhone/iPad)
- ✅ Android Chrome
- ✅ Desktop, Tablet, Mobile responsive

---

## 📞 Support

For customisation queries, contact: **info@akwellnessconsultants.com**

---

*© 2025 A&K Wellness Consultants. All rights reserved.*
