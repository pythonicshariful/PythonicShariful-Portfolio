# Pythonic Shariful — Portfolio Website

Main portfolio website for **Shariful Islam (Pythonic Shariful)** — Web Scraping
& Automation Expert.

GitHub repo: **https://github.com/pythonicshariful/PythonicShariful-Portfolio**

Stack: **Python Flask only** (Flask + Werkzeug, stdlib `sqlite3` — no SQLAlchemy,
no Node build step). Custom CSS in `static/css/`, vanilla JS in `static/js/`
(nav, scroll reveal, stats count-up, tools marquee — no build step, no 3D).

Design: orange theme (redesigned 2026-12-03 from Shariful's portrait
photo — the page background IS the photo's vivid orange `#F96A06`, in place
of the old white; near-black `#14100C` surfaces echo the coat — black cards,
black header pill, black buttons with warm-white text on orange; bright orange
`#FF8A3D` accents on the black surfaces, amber `#FFB347`), Plus Jakarta Sans
+ JetBrains Mono, responsive mobile-first (375 / 768 / 1024 / 1440px), from the
ui-ux-pro-max design skill. His portrait (`static/images/shariful-orange.jpg`,
900×1057, converted from the portrait he sent) is the photo everywhere on the
site now — hero (with a black frame and glow, lifting slightly on hover),
story section (square crop), About page, header avatar and og:image; the old
photos (`shariful.jpg`, `shariful-outdoor.jpg`) were removed from the repo on
2026-12-03. The hero is a split layout —
copy left (black headline, white gradient second line), portrait right — plus
social pills incl. WhatsApp, a browser-frame terminal with live typing
animation, drifting orbs, floating proof cards and tool chips. In-page scrolling
is smooth (`scroll-behavior: smooth`, disabled for reduced-motion users);
photos lift/scale subtly on hover. Favicon: Shariful's photo (face close-up crop of the portrait, orange
background) — `favicon.ico` 16/32/48 + `favicon-192.png` + `apple-touch-icon.png`
180, linked in `base.html`, theme-color `#F96A06`. (The earlier orange "PS"
monogram favicon.svg was replaced 2026-12-03 and removed from the repo.) UI
audit 2026-12-03 (all 7 pages, desktop + mobile): no horizontal overflow
anywhere, all images have alt text, FAQ single-open works, keyboard focus
visible, marquee loops; fixed in the same commit — invisible muted text on
black surfaces (`.cta-box .muted`, `.form .muted` now #C9BFB4), muted text on
orange darkened to #3D2410 (4.86:1), card + footer links raised to 44px tap
targets on mobile. Hero gradient headline is 2.96:1 (large display text, reads
fine) — left as is.
SEO: per-page meta descriptions, canonical URLs, Open Graph + Twitter cards,
JSON-LD Person &amp; WebSite schema, `/robots.txt` (admin disallowed) and a
dynamic `/sitemap.xml` (5 pages + all published projects). The old animated
bot GIF (`hero-bot.gif`) was removed from the repo on 2026-12-03; its builder
still lives in ~/workspace/hero-bot-gif/ if ever needed. (Marketplace rating
badges were removed 2026-11-23 — ratings change, so static numbers go stale.)

## Features

- Public site: Home (centred hero, count-up stats, story, services, tools
  marquee, dark How-I-Work section, featured work, FAQ, contact CTA card),
  About (photo + timeline + skill bars), Services, filterable
  Projects + project detail pages, Contact form (saved to SQLite, honeypot
  anti-spam), `/health` / `/api/health` JSON endpoint.
- Admin dashboard (`/admin`): session auth, stats, full CRUD for projects,
  services and skills, messages inbox (mark read/unread, delete), site
  settings (hero text, about text, links) and admin password change.
- SQLite database `instance/site.db`, created and seeded automatically on
  first run. Seeding only fills empty tables — restarting never wipes data.

## Run locally

```bash
cd PythonicShariful-Portfolio
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# First run (dev only — change the password immediately after login):
SECRET_KEY="dev-secret-change-me" ADMIN_PASSWORD="admin123" python app.py
# or: flask run --port 5002
```

Then open http://127.0.0.1:5002/

**Default admin login (first run only):**

- URL: http://127.0.0.1:5002/admin/login
- Username: `admin`
- Password: the value of `ADMIN_PASSWORD`, or the fallback `admin123` if
  `ADMIN_PASSWORD` is not set.

> **MUST-CHANGE WARNING:** `admin123` is a first-run fallback only. The
> dashboard shows a prominent warning banner until you change it. Change it
> in **Admin → Settings → Change Password** (minimum 8 characters), and set
> a strong `ADMIN_PASSWORD` + `SECRET_KEY` in the environment on the server.
> Never commit real secrets to the repo.

## Environment variables

| Variable | Purpose | Default |
|---|---|---|
| `SECRET_KEY` | Flask session secret | Random per-run key (with a warning) — set a fixed one in production |
| `ADMIN_PASSWORD` | First-run admin password | `admin123` fallback (change immediately) |
| `PORT` | Port to listen on | `5002` |

## Push to GitHub

```bash
git init
git add .
git commit -m "Initial portfolio website"
git remote add origin https://github.com/pythonicshariful/PythonicShariful-Portfolio.git
git branch -M main
git push -u origin main
```

The database (`instance/`, `*.db`) and `.env` are gitignored — they are never
pushed. Clone on the server and let the app create/seed its own database.

## Deploy on Ubuntu VPS (gunicorn + systemd + nginx, port 5002)

On the VPS (same pattern as the other Flask apps on this server):

```bash
cd /var/www
git clone https://github.com/pythonicshariful/PythonicShariful-Portfolio.git
cd PythonicShariful-Portfolio
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create `/etc/systemd/system/pythonic-shariful.service`:

```ini
[Unit]
Description=Pythonic Shariful Portfolio
After=network.target

[Service]
User=www-data
WorkingDirectory=/var/www/PythonicShariful-Portfolio
Environment="SECRET_KEY=<generate-a-long-random-secret>"
Environment="ADMIN_PASSWORD=<choose-a-strong-password>"
Environment="PORT=5002"
ExecStart=/var/www/PythonicShariful-Portfolio/.venv/bin/gunicorn -w 2 -b 127.0.0.1:5002 app:app
Restart=always

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now pythonic-shariful.service
sudo systemctl status pythonic-shariful.service
```

nginx snippet (inside your `server { ... }` block for the domain):

```nginx
location / {
    proxy_pass http://127.0.0.1:5002;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

Then `sudo nginx -t && sudo systemctl reload nginx`. Get a certificate with
certbot as usual for the domain. After first login, change the admin password
in Admin → Settings.

## Project structure

```
app.py                  Flask app: DB helpers, auth, public + admin routes, seed
config.py               Env-var reference (app.py reads env directly)
requirements.txt        Flask, Werkzeug, gunicorn
templates/              base, index, about, services, projects,
                        project_detail, contact, 404, 500
templates/admin/        base, login, dashboard, projects, project_form,
                        services, service_form, skills, messages, settings
static/css/             main.css, admin.css
static/js/              main.js (nav, reveal, stats count-up), admin.js
instance/site.db        SQLite DB (created on first run, gitignored)
```
