# JGWMI Website — Setup & Deployment Guide

## 📁 File Structure

```
jgwmi-site/
├── index.html          ← Main SPA website (all sections)
├── thank-you.html      ← Post-form submission redirect page
├── assets/
│   ├── logo.jpg        ← Church logo (replace placeholder)
│   ├── director.jpg    ← Spiritual Director portrait photo
│   └── hero-bg.jpg     ← Hero background image (optional)
└── README.md
```

---

## 🚀 Deploying to GitHub Pages

1. Create a new GitHub repository (e.g., `jgwmi-website`)
2. Upload all files from this folder into the repo root
3. Go to **Settings → Pages**
4. Under **Source**, select `Deploy from a branch` → `main` → `/ (root)`
5. Your site will be live at: `https://[your-username].github.io/jgwmi-website/`

---

## ✏️ Content Editing Checklist

Open `index.html` in any code editor. Search for `EDITABLE` to jump between content blocks.

### Required Changes:
- [ ] **Logo**: Add `assets/logo.jpg` and update the `.nav-logo` section to use `<img src="assets/logo.jpg" alt="JGWMI Logo" />`
- [ ] **Director Portrait**: Add `assets/director.jpg` and replace the `.director-img-placeholder` div
- [ ] **Spiritual Director Name**: Search `[Ptr. Full Name]` and replace throughout
- [ ] **All About sub-sections**: Fill in Character, Nature, Motto, Vision, Mission, Faith, G12
- [ ] **Church Address / Phone / Email**: Search `[Church Address Line 1]` etc.
- [ ] **Service Schedule**: Update Sunday and prayer meeting times
- [ ] **Church Directory**: Replace all `[Full Name]` rows in the table
- [ ] **Org Chart**: Update all `.org-node` boxes with real names and roles
- [ ] **Formspree Contact Form**: Replace `YOUR_FORM_ID` with your actual Formspree endpoint
- [ ] **Formspree Prayer Form**: Replace `YOUR_PRAYER_FORM_ID` with a separate Formspree form endpoint
- [ ] **Thank-you redirect URL**: Update the `_next` hidden input in the prayer form

---

## 📬 Setting Up Formspree (Free Form Processing)

1. Go to [https://formspree.io](https://formspree.io) and sign up (free tier allows 50 submissions/month)
2. Click **New Form** → name it "JGWMI Contact"
3. Copy the endpoint URL (e.g., `https://formspree.io/f/xabc1234`)
4. In `index.html`, find: `action="https://formspree.io/f/YOUR_FORM_ID"`
5. Replace `YOUR_FORM_ID` with your actual form ID
6. Repeat steps 2–5 for a second form named "JGWMI Prayer Request"

---

## 🖼️ Hero Background Image

For the hero section background, add a `hero-bg.jpg` to the `assets/` folder.
- Recommended: 1920×1080px or larger
- Suggested subjects: church building exterior, congregation worship, or abstract spiritual imagery
- If no image is provided, the deep blue gradient renders beautifully on its own

---

## 🔗 Social Media Links (Already Configured)

| Platform    | URL                                          |
|-------------|----------------------------------------------|
| Facebook    | https://www.facebook.com/joshuagenchurch     |
| Twitter / X | https://x.com/joshuagenchurch               |
| Instagram   | https://www.instagram.com/joshuagenchurch/   |
| YouTube     | https://www.youtube.com/@JGWMI               |

---

## ♿ Accessibility Features Built In

- Skip-to-content link for keyboard users
- ARIA roles and labels on nav, tabs, and forms
- Semantic HTML5 (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`)
- Form labels properly associated with inputs
- `prefers-reduced-motion` respected for animations

---

## 📱 Responsive Breakpoints

| Screen Width | Layout                      |
|--------------|-----------------------------|
| > 900px      | Full desktop layout         |
| 640–900px    | Tablet: stacked columns     |
| < 640px      | Mobile: hamburger nav, full-width forms |
