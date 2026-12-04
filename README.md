# Weita — Personal Website

Source code of my personal website: **[weita.org](https://weita.org)**

Hi, I'm **Songjag (Weita)** — a student passionate about technology and games. This site is my personal space to share what I build and learn.

## Features

- **Interactive terminal** — a working terminal on the homepage (`songjag@space:~$`). Try the commands `help`, `info`, `project` and `clear`.
- **Featured Projects** — a showcase of things I've been working on.
- **Resource Library** — useful resources and tools I want to share, loaded dynamically from `data/share.json` and grouped by topic.
- **About & Contact** — a short intro plus my GitHub, email, Telegram and Zalo links.
- Fully static: plain HTML, CSS and JavaScript — no build step, no framework.

## Tech

- HTML5 / CSS3 / vanilla JavaScript
- Hosted on **GitHub Pages** with the custom domain `weita.org`

## Project structure

```
.
├── index.html          # Main page
├── CNAME               # Custom domain (weita.org)
├── css/
│   └── styles.css      # All styles
├── scripts/
│   └── script.js       # Mobile menu, terminal, resource library loader
├── data/
│   └── share.json      # Resource Library content
└── assets/
    ├── avatar.jpg
    └── signature.png
```

## Run locally

Because the Resource Library is loaded with `fetch()` from `data/share.json`, opening `index.html` directly from disk won't load it. Run a small local server instead:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Deployment

The site is deployed to GitHub Pages via the workflow in `.github/workflows/deploy.yml` and served at **https://weita.org**.

## Contact

- GitHub: [@Songjag](https://github.com/Songjag)
- Email: contact@weita.org
- Discord: [@Songjag](https://discord.com/users/1002018505601863730)

---

© 2025 Weita. Made with ♥ by Song Jag.
