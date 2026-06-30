# Lisa Bezzina — Personal Portfolio Site

A single-page personal portfolio for **Lisa Bezzina**, a Social Media & Marketing Professional based in Austin, TX.

## What's in this bundle

- **`index.html`** — the complete, self-contained portfolio. All CSS, JavaScript, fonts (system stack), and the headshot image are inlined into this one file. It works offline and can be opened in any browser or dropped onto any static host as-is.
- **`README.md`** — this file.
- **`CLAUDE_CODE_PROMPT.md`** — a ready-to-paste prompt for getting the site live with Claude Code.

> **Note on the file:** `index.html` is a *finished design reference*, not framework code. It's intentionally a single static HTML file. You can deploy it directly, OR recreate it inside an existing codebase (React/Next/Astro/etc.) using that project's patterns. For a personal portfolio, deploying the static file as-is is the fastest path.

## Fidelity

**High-fidelity.** Final colors, typography, spacing, and interactions. Recreate pixel-perfectly if porting into a framework.

## Sections (top to bottom)

1. **Hero** — Name, title ("Social Media & Marketing Professional"), Austin TX location, email + `@lisabezzina`, punchy tagline, headshot (circular), and two CTAs (Get in touch / Download résumé). Dark teal background.
2. **By the Numbers** — Six stat cards: `$300 → $7,000` daily revenue (large feature card), `6+` years, `3` platforms, `$0` paid ads, plus two dashed "Your stat here" placeholder cards.
3. **Work Experience** — Inkwell Body Piercing Studio, Owner & Operator (2018–2024), with role summary and 5 result bullets.
4. **Skills & Tools** — Pill/chip badges (Instagram, TikTok, Facebook, Content Creation, Short-Form Video, Brand Building, AI Tools & Automation, Social Media Scheduling, Client Retention, Team Leadership).
5. **Client Work** — 6-card image grid; each card has an image slot, a results badge, and a caption placeholder ("Add your photo / caption here").
6. **Contact / Hire Me** — Email, Instagram, and a Download résumé button.

## Design tokens

**Colors**
- Teal (primary dark / hero & footer bg): `#103b39`  · deeper `#0a2a28` · soft `#18514d`
- Cream (page bg): `#f7f3ec` · alt section bg `#efe7da`
- Ink (body text on light): `#16202f` · muted `#5c6678`
- Gold (accent): `#c8a24a` · accent-ink (dark gold for labels on light): `#7a5e1c`
- Dark text used on gold buttons/cards: `#241612`

**Typography**
- Family: `"Helvetica Neue", Helvetica, "Segoe UI", system-ui, -apple-system, Arial, sans-serif`
- Display headings: weight 600, letter-spacing `-0.02em`, sizes via `clamp()` up to ~92px (hero) / ~54px (section H2)
- Body: weight 400–500, 15–17px, line-height ~1.6
- Monospace placeholders: `ui-monospace, Menlo, monospace`

**Radius / shape**
- Cards: 16–22px · Pills & buttons: 999px · Headshot: circle

**Spacing** — Section padding `clamp(56px, 8vw, 108px)` vertical; max content width `1140px`.

**Interactions**
- Scroll-reveal: elements fade + translateY(22px) → 0 on enter (IntersectionObserver, ~0.7s ease).
- Buttons lift on hover (`translateY(-2px)` + soft shadow). Skill chips invert to teal on hover.
- Fully responsive via `clamp()`, `auto-fit`/`auto-fill` grids, and `flex-wrap` (no media queries needed).

## Tweakable options (in the source design component)

Accent color, accent-ink, hero layout (photo right/left/centered), reveal animations on/off, and a résumé URL. These live in the `.dc.html` source; in the deployed `index.html` they're baked to their defaults.

## Assets

- Headshot — provided by Lisa, inlined into `index.html` (no external file needed).

## Placeholders to fill before/after going live

- Real headshot is already in place (swap if desired).
- Two blank stat cards ("Your stat here").
- Six portfolio cards: real photos, captions, and result badges.
- "Download résumé" links currently point to `#` — set to the real résumé URL/file.
- Email shown as `lisa.bezzina@email.com` and Instagram `@lisabezzina` — confirm/replace with real contact.
