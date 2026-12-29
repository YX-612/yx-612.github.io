# yx-612.github.io

Personal homepage of **喻湘 (YX-612)** → <https://yx-612.github.io/>

Hand-written static site: HTML + CSS only, no build step, no external fonts or frameworks.

## Structure

| Path | What |
|---|---|
| `index.html` | the single page: hero, selected work (gacha-lab / LedgerFlow / psy-lab), background, team, contact |
| `assets/style.css` | the blue-white theme |
| `assets/resume.pdf` | public résumé — phone number removed |
| `assets/team-poster.jpg` | 《专业团队》 poster (1920×1080) — the Our Team section |
| `assets/team-avatar.jpg` | square avatar cut from the suit tile |

## Preview locally

Open `index.html` in a browser, or:

```bash
python -m http.server 8000
```

## Updating

Edit `index.html` / `assets/style.css` and push to `main`; GitHub Pages publishes automatically.
