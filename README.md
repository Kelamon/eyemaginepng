# Eyemagine Limited — Website

**PNG's Premier AI Brand Studio**
AI-powered branding, logos, stationery, and marketing — built on free-tier cloud infrastructure.

---

## Tech Stack

| Layer | Tool | Cost |
|---|---|---|
| Code & version control | GitHub | Free |
| Frontend hosting | Netlify | Free |
| Backend AI API | Render (FastAPI) | Free |
| Text AI | Anthropic Claude | Pay-as-you-go |
| Image AI | Hugging Face FLUX.1 | Free tier |

---

## Project Structure

```
eyemagine/
├── index.html          ← Main website (single-page app)
├── assets/
│   └── logo.png        ← Eyemagine logo
├── netlify.toml        ← Netlify deploy config
├── render-backend/     ← Python FastAPI backend (optional, for Render)
│   ├── main.py
│   └── requirements.txt
└── README.md
```

---

## Setup Guide

### Step 1 — Get your API keys

**Claude (Anthropic) — for text generation:**
1. Go to https://console.anthropic.com
2. Sign up → API Keys → Create key
3. Copy the key (starts with `sk-ant-...`)

**Hugging Face — for image generation:**
1. Go to https://huggingface.co/settings/tokens
2. New token → Read access → Copy key (starts with `hf_...`)

### Step 2 — Add keys to index.html

Open `index.html` and find these two lines near the bottom:

```js
const CLAUDE_KEY = 'PASTE_YOUR_ANTHROPIC_KEY_HERE';
const HF_KEY = 'PASTE_YOUR_HF_KEY_HERE';
```

Replace with your actual keys.

> **Security tip:** For production, move keys to Netlify environment variables
> and use a serverless function (Netlify Functions) to proxy API calls.
> Never expose real API keys in public GitHub repos.

### Step 3 — Push to GitHub

```bash
git init
git add .
git commit -m "Initial Eyemagine site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/eyemagine.git
git push -u origin main
```

### Step 4 — Deploy to Netlify

1. Go to https://app.netlify.com
2. Click "Add new site" → "Import an existing project"
3. Connect GitHub → select `eyemagine` repo
4. Build settings: leave blank (static site)
5. Click "Deploy site"

Your site is live in ~30 seconds at a Netlify URL.
Add your custom domain under Site Settings → Domain Management.

### Step 5 (Optional) — Deploy Render backend

Only needed if you want server-side API key protection or advanced features.

1. Go to https://render.com → New Web Service
2. Connect your GitHub repo → select `render-backend/` as root
3. Runtime: Python 3 | Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
4. Add environment variables: `CLAUDE_KEY`, `HF_KEY`
5. Deploy — your API endpoint will be at `https://eyemagine-api.onrender.com`

---

## Updating the Site

```bash
# Make your changes to index.html
git add .
git commit -m "Update: describe what you changed"
git push
```

Netlify auto-deploys in ~20 seconds. No FTP, no cPanel, no manual uploads.

---

## Services Running

- **AI Logo Generator** → Claude generates SVG logo concepts
- **Stationery Pack** → Claude generates letterhead, invoice, quote templates
- **Marketing Content** → Claude generates 30-day social media calendar
- **Image Generation** → FLUX.1 generates photorealistic visuals (requires HF key)

---

## Contact

Eyemagine Limited | IPA Reg: 1-127556 | TIN: 501610299
P.O. Box 1734, Waterfront, NCD, Papua New Guinea
eyemaginepng@gmail.com | WhatsApp: +675 7060 1704
