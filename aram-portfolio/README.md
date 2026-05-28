# Aram Inventory — Portfolio Website

A portfolio showcase website for the **Aram Inventory** mobile app, displaying all app screens in a polished, CV-ready format.

## 🚀 Live Demo

Hosted on Vercel: _add your URL here after deployment_

## 📱 About the App

Aram Inventory is a Flutter mobile app for inventory management with:
- Role-based access control (Admin, custom user types)
- Product management (add, image upload, pricing in SAR)
- Inventory tracking with color-coded stock levels
- Order creation and order history
- Firebase Firestore + Auth backend

## 🗂 Project Structure

```
aram-portfolio/
├── index.html          ← Main portfolio page (single file)
├── public/
│   └── screenshots/    ← 11 app screenshots
└── README.md
```

## 🛠 Deploy to Vercel

### Option A — Vercel CLI
```bash
npm i -g vercel
vercel --prod
```

### Option B — Vercel Dashboard
1. Push this repo to GitHub
2. Go to [vercel.com](https://vercel.com) → New Project
3. Import your GitHub repo
4. Framework: **Other** (static HTML)
5. Click **Deploy**

No build step needed — it's pure HTML/CSS/JS.

## 📋 GitHub Setup

```bash
git init
git add .
git commit -m "Initial commit: Aram Inventory portfolio"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/aram-portfolio.git
git push -u origin main
```
