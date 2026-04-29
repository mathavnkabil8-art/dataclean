# DataClean AI

A free, no-sign-in AI-powered data cleaning web app built with vanilla HTML/CSS/JS and Claude AI.

## Features

- 📂 Upload CSV, Excel (.xlsx/.xls), JSON, or TXT files
- 📋 Paste raw CSV data directly
- 🔴 Detect & fix ERROR values (`#ERROR!`, `NaN`, `#REF!`, etc.)
- 🟣 Detect & fix UNKNOWN/N/A/null placeholders
- 🔗 Remove duplicate rows
- 📅 Standardize date formats to DD/MM/YYYY
- ✦ Fill missing/blank cells with smart defaults
- ✉ Validate & repair email addresses
- ✂ Trim extra whitespace
- 📊 Column quality profile with completeness scores
- 🤖 Floating AI companion (DataBot) powered by Claude
- ⬇️ Export cleaned data as CSV or JSON
- 💯 100% free, no login, no data leaves your browser

## Tech Stack

- Vanilla HTML + CSS + JavaScript (no frameworks)
- [SheetJS](https://sheetjs.com/) for Excel parsing
- [Anthropic Claude API](https://www.anthropic.com/) for AI chat companion
- Google Fonts (Space Grotesk + JetBrains Mono)

## Getting Started

### Option 1 — Open directly in browser
Just open `index.html` in any modern browser. No build step needed.

### Option 2 — Serve locally (recommended for API calls)
```bash
# Using Python
python3 -m http.server 8080

# Using Node.js (npx)
npx serve .

# Using VS Code
# Install the "Live Server" extension, then right-click index.html → Open with Live Server
```

Then visit `http://localhost:8080` in your browser.

## ⚠️ API Key Setup

The AI companion (DataBot) calls the Anthropic Claude API directly from the browser.

> **For production use**, you should proxy API calls through a backend server to keep your API key secret. Never expose your API key in client-side code in a public deployment.

To use the AI features locally:
1. The app calls `https://api.anthropic.com/v1/messages` directly
2. This works in local development but **will be blocked by CORS in most deployments**
3. For deployment, add a simple backend proxy (Node/Express, Python/Flask, etc.)

## Project Structure

```
dataclean-ai/
├── index.html      # Entire app (single file)
├── README.md       # This file
├── .gitignore      # Git ignore rules
└── LICENSE         # MIT License
```

## Deployment

### GitHub Pages
1. Push to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, root folder
4. Your app will be live at `https://yourusername.github.io/dataclean-ai/`

> Note: The Claude API calls may fail due to CORS on GitHub Pages. You'll need a backend proxy for full AI functionality in production.

### Netlify / Vercel
Drag and drop the folder into [Netlify Drop](https://app.netlify.com/drop) or connect your GitHub repo — deploys instantly.

## License

MIT — free to use, modify, and distribute.
