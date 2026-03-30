# ✦ INTERIA LUXE — AI Interior Design Studio

An AI-powered Indian interior design web app. Upload a room photo, pick a style, and get a full redesign concept including colour palette, furniture picks, materials, lighting plan, and expert tips — powered by Claude Vision API.

---

## 🚀 Quick Deploy (3 options)

### Option 1 — Netlify (Easiest, Free)

1. Go to [netlify.com](https://netlify.com) and sign up / log in
2. Click **"Add new site"** → **"Deploy manually"**
3. Drag and drop the `public/` folder onto the Netlify deploy area
4. Done — you get a live URL instantly like `https://interia-luxe.netlify.app`

**Or via Netlify CLI:**
```bash
npm install -g netlify-cli
netlify login
netlify deploy --dir=public --prod
```

---

### Option 2 — Vercel (Recommended for Node)

1. Install Vercel CLI:
```bash
npm install -g vercel
```

2. Install dependencies:
```bash
npm install
```

3. Deploy:
```bash
vercel
```

4. Follow prompts → your app is live at `https://interia-luxe.vercel.app`

**Or connect GitHub for auto-deploy on every push:**
- Push this repo to GitHub
- Go to [vercel.com](https://vercel.com) → Import Project → select your repo
- Vercel auto-detects settings from `vercel.json`
- Every push to `main` auto-deploys

---

### Option 3 — GitHub Pages (Free Static)

1. Push to GitHub
2. Go to repo **Settings** → **Pages**
3. Source: **Deploy from a branch** → select `main` / `public` folder
4. Your app is live at `https://yourusername.github.io/interia-luxe`

> ⚠️ Note: The Anthropic API is called directly from the browser (client-side). This works out of the box — no backend needed. The API key is handled automatically by the Claude.ai environment.

---

## 💻 Run Locally

```bash
# Install dependencies
npm install

# Start server
npm start

# Open browser
open http://localhost:3000
```

Or even simpler — just open `public/index.html` directly in your browser. No server needed for local testing.

---

## 🏗️ Project Structure

```
interia-luxe/
├── public/
│   └── index.html        ← The entire app (single file)
├── server.js             ← Express server (for Vercel/Heroku)
├── package.json          ← Node dependencies
├── vercel.json           ← Vercel deployment config
├── netlify.toml          ← Netlify deployment config
├── .gitignore
└── README.md
```

---

## ✨ Features

- 📸 **Room photo upload** — drag & drop or click to browse
- 🎨 **8 Indian design styles** — Rajasthani, Kerala, Mughal, Modern, Boho, South Indian, Haveli, Art Deco
- 🏠 **6 room types** — Living Room, Bedroom, Kitchen, Office, Dining, Bathroom
- 🤖 **Claude Vision AI** — analyses your actual room photo
- 🎯 **Full design concept** — colour palette, furniture, materials, lighting, tips
- 🌓 **Dark / Light theme** toggle with localStorage persistence
- 📱 **Fully responsive** — mobile, tablet, desktop

---

## 🎨 Design System

| Token | Dark | Light |
|-------|------|-------|
| Background | `#000000` | `#fff8f4` |
| Card | `#111111` | `#ffffff` |
| Accent | `#ff6b1a` | `#ff6b1a` |
| Border | orange 18% | orange 18% |

---

## 🛠️ Tech Stack

- **Frontend:** Vanilla HTML, CSS, JavaScript (zero dependencies)
- **AI:** Anthropic Claude Vision API (`claude-sonnet-4-20250514`)
- **Backend:** Express.js (optional, for server deployment)
- **Fonts:** Cormorant Garamond + DM Mono (Google Fonts)

---

## 📝 Notes

- The app calls the Anthropic API directly from the browser
- No API key setup needed when running inside Claude.ai
- For standalone deployment, you'd add your own API key via a backend proxy
- All state is client-side — no database needed
