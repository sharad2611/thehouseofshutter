# The House of Shutter — Deployment Guide

## 🚀 Deploy to Netlify (Free)

### Step 1 — Push to GitHub

1. Go to [github.com](https://github.com) and create a **new repository** (e.g. `house-of-shutter`)
2. Download this project as a ZIP and unzip it
3. Open Terminal in the unzipped folder and run:

```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/YOUR_USERNAME/house-of-shutter.git
git push -u origin main
```

---

### Step 2 — Deploy on Netlify

1. Go to [netlify.com](https://netlify.com) and sign up (free)
2. Click **"Add new site"** → **"Import an existing project"**
3. Choose **GitHub** and select your repository
4. Build settings:
   - **Build command**: *(leave blank)*
   - **Publish directory**: `.`
5. Click **"Deploy site"**

Your site will be live at a URL like: `https://house-of-shutter.netlify.app`

---

### Step 3 — Enable the CMS (Decap CMS)

1. In Netlify dashboard → **Site Settings** → **Identity**
2. Click **"Enable Identity"**
3. Under **Registration** → set to **"Invite only"** (so only you can log in)
4. Scroll to **"Git Gateway"** → click **"Enable Git Gateway"**
5. Go to **Identity** tab → click **"Invite users"** → enter your email
6. Check your email and accept the invite — set your password

✅ You can now log into your CMS at: `https://your-site.netlify.app/admin`

---

### Step 4 — Connect Your Domain

1. Buy your domain (e.g. `thehouseofshutter.com`) from:
   - [Namecheap](https://namecheap.com) (~$12/yr)
   - [Google Domains](https://domains.google)
   - [GoDaddy](https://godaddy.com)

2. In Netlify → **Domain Settings** → **"Add custom domain"**
3. Enter your domain name (e.g. `thehouseofshutter.com`)
4. Netlify will show you **DNS records** to add. Go to your domain registrar and add:

| Type  | Name | Value                        |
|-------|------|------------------------------|
| A     | @    | 75.2.60.5                    |
| CNAME | www  | your-site.netlify.app        |

5. Wait 10–30 minutes for DNS to propagate
6. Netlify auto-provisions a **free SSL certificate** (HTTPS) ✅

---

## 📝 Using the CMS

Once deployed, go to `https://your-domain.com/admin` and log in.

### Adding a Blog Post
1. Click **"Blog Posts"** → **"New Blog Post"**
2. Fill in: Title, Date, Category, Cover Image, Excerpt, Body
3. Toggle **"Featured"** on for the main hero post
4. Click **"Publish"** — it goes live within ~30 seconds

### Uploading Portfolio Photos
1. Click **"Portfolio Galleries"** → choose a category (e.g. Weddings)
2. Click **"Add photo"** → upload from your computer
3. Save — photos appear on your portfolio page automatically

### Updating Contact Info
1. Click **"Site Settings"** → **"Contact Info"**
2. Edit email, phone, location, booking season
3. Save

---

## 📁 Project Structure

```
/
├── index.html          ← Homepage
├── portfolio.html      ← Portfolio page
├── blog.html           ← Blog page
├── admin/
│   ├── index.html      ← CMS admin panel
│   └── config.yml      ← CMS configuration
├── _data/
│   ├── posts.json          ← Blog posts data
│   ├── contact.json        ← Contact info
│   ├── gallery-weddings.json
│   ├── gallery-engagement.json
│   ├── gallery-prewedding.json
│   ├── gallery-babyshower.json
│   └── gallery-portraits.json
├── uploads/
│   └── media/          ← Uploaded photos go here
└── netlify.toml        ← Netlify configuration
```

---

## ❓ Need Help?

- Decap CMS docs: [decapcms.org/docs](https://decapcms.org/docs)
- Netlify docs: [docs.netlify.com](https://docs.netlify.com)
- DNS help: [docs.netlify.com/domains-https](https://docs.netlify.com/domains-https/custom-domains/)
