# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Single-file static marketing site for "Laura Nails" — in-home manicures/pedicures in Medellín. Bilingual: Spanish-default with an English toggle. **WhatsApp is the only contact channel** — no email, no contact form, no phone display, no social links anywhere on the site. Booking happens via WhatsApp deep links with language-aware pre-filled messages. There is no backend, no auth, no package manager, no build step.

Tracked files at the root:

- `index.html` — the home page, live since 2026-12-24: the "El mirador" design. A hand held up over a drawn Medellín, with nails the visitor paints. The only page meant for customers and search engines. See "Architecture (`index.html`, El mirador)" below.
- `disenos.html` — the showcase (`noindex`): a neutral page with a live thumbnail and link for each of the six designs. It was the home page from 2026-11-15 to 2026-12-24. The home page does not link to it; the design options do.
- `color.html` — the design that was live until 2026-11-15 (HTML + inline CSS in `<style>` + inline JS in `<script>`). "Pick your polish" design: a saturated color field, sign-painter headline, photos cropped to nail shapes, and a five-shade picker that repaints the whole page.
- `zine.html` — an earlier design (art-zine: collage hero, marquees, spinning stamp), kept as an option. Restyled 2026-11-15 by a CSS block at the end of its `<style>` ("Restyle"): white paper instead of cream, a sharper sunset palette, serif italics instead of handwriting for the big accents, a smaller hero headline, and its flowers, stars, arrows, tildes and emoji removed from the markup and strings. Deleting that block restores the old colors but not the removed symbols.
- `classic.html` — the earliest design, kept as an option. Restyled 2026-11-15 by a CSS block at the end of its `<style>` ("Night edition"): it redefines the six color variables to a deep plum page with guayaba pink as the accent, plus larger headlines and card hover. Sections and markup are unchanged; deleting the block restores the cream look. The user asked for this ("improve design for last two sites in showcase", keeping the flow) and dislikes cream + serif + terracotta pages.
- `3d.html` — design option (`noindex`). Light page with five lacquered 3D nails drawn with three.js (loaded from the jsDelivr CDN). The nails rearrange per section (`data-pose` on each section), tilt toward the pointer, and tapping one sets the page shade. Shares the `shade` and `lang` localStorage keys with `color.html`.
- `chat.html` — design option (`noindex`). An interactive conversation with Laura. All topics sit hidden in `.bank` as `<section class="topic" data-topic="…">`; tapping a suggested question moves that topic into the thread, Laura "types" and her messages arrive one by one, then the next questions are offered (order set by `MAIN`, `SUBS`, `FAQ` in the script). "Reservar" on a service card starts a three-step booking (service, day, area) that ends in one prefilled WhatsApp link. The message box is a real input: whatever is typed opens WhatsApp with that text. Nothing is generated; it is fixed copy played in the order asked. Without JavaScript the bank shows as a plain thread. The conversation lines (keys starting `x.`, in the `CHAT` object) exist only in this file and restate the site's facts, so a fact change must be made there too. History: the user called v1 "shabby text and design" and v2 "static text"; this is v3.
- `3d.html`, `chat.html` and `index.html` each carry a copy of the `I18N` object from `color.html`. A copy change in `color.html` must be repeated in all three.
- The designs share no CSS, fonts, or class names. Don't propagate edits between them unless asked.
- `og-image.jpg` — 1200×630 social link-preview card. Referenced by `<meta property="og:image">` in every page. Replaced 2026-12-24 with a card in the `index.html` look; the previous one printed an old WhatsApp number. Never put a number on it.
- `laura-nails.webp`, `laura-abtme.webp`, `img1.webp` — photos used by `color.html` and `zine.html`. WebP at quality ~82; if you replace one, keep WebP and re-export at the same quality.
- `laura-recorte.webp` — Laura cut out of `laura-abtme.webp` on a transparent background, so the salon behind her is gone (she works at the client's place). Used only by `index.html`.
- `service-gel.jpg`, `service-manicure.jpg`, `service-pedicure.jpg` — used only by `classic.html`'s services section.

`.remember/` (Claude Code memory), `py.log`/`py.err.log` (artifacts from the optional `python -m http.server`), and `img1.png` (uncompressed source for `img1.webp`) may exist locally but are not part of the site — safe to ignore.

## Commands

No `package.json`, no test runner, no linter, no build pipeline. To work on the site:

- **View locally:** open `color.html` directly in a browser (file://) — images load because they sit beside it. All three HTML files work via `file://`.
- **Optional local server** (only needed if you want HTTP semantics): `python -m http.server 8910` from the repo root.
- **Deploy:** GitHub Pages serves the repo automatically; whatever lives at `index.html` on `main` is the home page. To swap which design is live, rename the files, then fix the names in `disenos.html`, the `og:url`, the canonical link and the `noindex` line.
- **Screenshots:** headless Chrome on macOS will not go narrower than 500px, so test phone widths by loading the page in a 390px-wide `<iframe>`. Headless also does not tick main-thread transitions, so the FAQ looks stuck closed there; check it in a real browser.

## Architecture (`color.html`)

Section order: nav → hero (headline, nails, text + CTAs, color picker) → facts strip → services (price list, add-ons, pricing notes, group block) → about → how-it-works → faq → closing CTA → footer. Pricing lives inside the services section; there is no separate pricing section.

Recurring patterns worth understanding before editing:

- **Shades drive every color.** `<html data-shade="…">` selects one of five shades named after Medellín fruit and sky: `guayaba` (default), `lulo`, `aguacate`, `cielo`, `mora`. Each shade defines six tokens at the top of the stylesheet: `--paint` (the polish color), `--on-paint` (text/buttons on it), `--deep` (body text and dark blocks), `--tint` (page background), `--wash` (alternate section background), `--shadow` (the offset drop shade). Nothing else in the CSS hard-codes a color, apart from the swatch buttons' inline `--sw` values, which must match each shade's `--paint`. To add or retune a shade, edit the token block, the swatch button, and the regex in the `<head>` script. `--on-paint` on `--paint` and `--deep` on `--tint`/`--wash` must stay at 4.5:1 or better.
- **Background contexts.** `.on-paint`, `.on-deep`, and `.on-wash` set a section's background and reassign the context tokens (`--btn-bg`, `--btn-fg`, `--ring`, `--rule`, `--soft`), so buttons, focus rings, hairlines, and secondary text adapt without per-section overrides.
- **The picker.** `.swatch` buttons in the hero call `paintFrom()`, which swaps `data-shade` inside `document.startViewTransition` and animates a circular clip from the tapped swatch, so the new color spreads across the page like polish. Falls back to an instant swap when the API is missing or reduced motion is on. The choice persists to `localStorage('shade')`, and a tiny script in `<head>` restores it before first paint. `<meta name="theme-color">` follows the shade. The shade names are site colors only; nothing claims Laura stocks polish in them, and the WhatsApp prefill does not mention them.
- **The nail shape** is one `border-radius` value, `--nail-radius` (almond tip, shallow cuticle curve), applied by `.nail`. It frames the hero and about photos, the picker swatches, and the step numbers. `.nail::after` is the gloss streak.
- **Two typefaces**, both from Google Fonts: **Shrikhand** (single weight; headline, section titles, prices, wordmark, signature) and **Asap** (variable weight and width; everything else). The hero and closing headlines carry a hard offset `text-shadow` in `--shadow`, borrowed from hand-painted salon window lettering. No monospace, no script face.
- **Icons** are two inline SVG `<symbol>`s (`#i-wa`, `#i-check`) at the top of `<body>`, referenced with `<use>`.
- **i18n is attribute-driven, with Spanish as the unconditional default.** A single `I18N` object in the inline `<script>` holds both `es` and `en` dictionaries with flat dotted keys (`hero.title`, `svc-1.name`, `faq.q1`, etc.). HTML elements opt in via three attributes:
  - `data-i18n="key"` — replaces `textContent`.
  - `data-i18n-aria="key"` — sets `aria-label`.
  - `data-i18n-alt="key"` — sets `alt` on `<img>` elements.
  - `setLang(lang)` also rewrites `document.title`, `<meta name="description">`, the `<html lang>` attribute, and the `aria-pressed` state of the `[ES][EN]` toggle. The choice persists to `localStorage('lang')`. The init logic does NOT respect `navigator.language` — first-time visitors always land on Spanish (this was an explicit user requirement).
- **Hero headline sizing is per language.** Each of the two headline spans is its own block with `text-wrap: balance`. English runs longer, so `html[lang="en"] .hero h1` has its own font sizes. Re-check both languages at 320, 390, and desktop widths after changing headline copy.
- **WhatsApp links are dynamic and language-aware.** The `WA_URL` constant in the inline `<script>` holds the bare number (`https://wa.me/573006159715` — Laura's real number). Every CTA carries `data-wa` plus a plain `href` to the same number as a no-JS fallback. An element can carry `data-wa-text-key="some.i18n.key"` to pre-fill a message in the active language; without it, the fallback is `wa.default-text`. `setLang()` rebuilds every `[data-wa]` href. To change the number, edit `WA_URL` and the fallback `href`s.
- **Hero layout.** A CSS grid with named areas. On phones the order is headline → nails → text and CTAs → picker; `.hero-side` (nails + picker) uses `display: contents` there. From 940px it becomes the right-hand column. The three nails overlap on a 12-column grid: a plain glossy nail, Laura's photo, the nail-art close-up.
- **Motion.** One load moment: the three hero nails reveal from cuticle to tip (`paint-on`, clip-path). Everything else answers an action (repaint, FAQ open, button hover). There are no scroll-reveal animations and no marquees; don't add them back. `prefers-reduced-motion` disables all of it.
- **FAQ accordion** uses a `grid-template-rows: 0fr → 1fr` transition (not `max-height`) so any answer length animates without magic numbers. Each question is a real `<button>` with `aria-expanded`; JS toggles `.is-open` on the `.faq-item`. The collapsed state only applies under `html.js`, so answers stay readable without JavaScript.
- **Services are a price list**, not cards: `.menu-item` rows laid out with grid areas (name, desc, time, price, book). The combo row is `.is-featured` and takes the paint color. Each "Reservar / Book" link uses `aria-labelledby` to read as "Reservar Manicure Clásico".
- **Mobile sticky WhatsApp button (`#wa-fab`)** sits after `</footer>`, is hidden from 768px up, and gets `.is-visible` once `window.scrollY > 600`.
- **Hero photo framing** (don't shuffle without intent): `laura-nails.webp` is anchored `center top` so her face and hands stay in frame; `img1.webp` sits at `42% center`. The about section uses `laura-abtme.webp` only.

## Architecture (`index.html`, El mirador)

The idea: after a manicure you hold your hand out against the view. The visitor paints four nails, picks a time of day, and that becomes the WhatsApp message.

- **Time of day lights the page.** `<html data-time="manana|tarde|noche">` sets every color except polish and skin. The tokens are registered with `@property`, so the browser fades between them. The first value is the real hour in Medellín (UTC-5), set in `<head>`. The hero control and the "por la …" choice in the closing sentence are the same setting.
- **Drawings are static inline SVG.** `#valley` (mountains, houses, Metrocable, towers, the Coltejer needle) and `#hand-art` were generated once and pasted in; they are reused with `<use>` lower down the page. Colors come from the CSS classes, not the paths.
- **The lacquer is raw WebGL2, no library.** Each nail has a float texture: rgb is color, alpha is thickness. `SPLAT` lays polish along a brush segment, `LEVEL` lets it flow flat, `SHADE` lights it with a reflection of the valley (`LIGHT` holds the colors per time of day). It only runs while polish is settling. `STROKE` draws the service brushstrokes, whose length is the service time.
- **Nail geometry** is in `NAILS` (position on the 860x900 hand) and `OUTLINE` (shape). The `.hit` buttons over the nails use the same numbers as inline percentages; change them together.
- **Tools match what Laura does** (full color, French tips, a simple line), per the FAQ. The polish colors are for playing; the message asks "¿Tenés algo parecido?" and never claims she stocks them.
- **`look()`** turns the painted nails into words from a coarse grid kept in JS. `after()` refreshes the recap, the links and the closing sentence, and must run after any change to the nails.
- **Strings:** shared ones in `I18N`, the ones only this design uses in `OWN` (keys `m.*`).
- **Motion:** one load moment (three nails get painted, the fourth is left bare with "Falta una. Pintala vos."). The service strokes paint in once, all at the same speed.
- **Fallbacks:** without WebGL the nails are flat SVG and a tap still colors them; without JavaScript the page is static and the links work; reduced motion skips the painting animation.
- Checked 2026-12-24 in Chrome and WebKit (Safari's engine) at 320 to 1920px. Not yet checked on a real phone.

## Prices are switched off (2026-11-15)

The user decided the site should not show prices. Every design carries `data-prices="off"` on `<html>`:

- CSS hides every element marked `data-price` (the amounts, the USD conversion note; in `classic.html` the whole pricing section and its nav links).
- In `color.html`, `3d.html`, `chat.html`, `index.html` and `zine.html` a `NO_PRICE` block in the script, just before the first `setLang` call, replaces the lines that quoted a price: the service buttons read "Consultar precio" / "Ask the price", the WhatsApp prefills ask for the price, the combo no longer names the saving, and `services.sub` gains "Los precios te los paso por WhatsApp."
- The real prices are still in each `I18N` object. To show them again, set `data-prices="on"`; the static HTML then briefly shows the no-price wording until the script runs.
- Do not add amounts back in new copy while this is off. My advice had been to keep prices (tourists trust a posted price); the user chose to remove them.

## Copy & voice

The brand voice is Laura speaking — a paisa from Medellín, casual and warm. Voice rules from explicit user feedback that must hold for any future edits:

- **No em dashes (—) anywhere on the rendered site, in either language.** Use commas, periods, "since," or "but" instead. (En dashes also avoided.) When translating EN content into ES (or vice versa), watch for em dashes that sneak in via translation — they're a common AI tell.
- **Be honest about capabilities.** Spanish is Laura's native language; English is in-progress with Google Translate as a helper. The site mentions this explicitly in the FAQ ("Google Translate y yo somos un buen equipo") and the facts strip ("ES + EN con ayudita de Translate"). Don't reintroduce confident bilingual claims.
- **No fabricated metrics.** No "+500 clients", no "4.9★ rating", no "since 2018". Laura's actual story is "paisa, 2 años haciendo uñas, friends + neighbors + tourists". The facts strip under the hero is honest: `100% a domicilio`, `45 a 75 min por servicio`, `ES + EN con ayudita de Translate`.
- **Avoid AI-sounding marketing patterns** in both languages: parallel triplets, "designed/curated/elevated," "comfort/experience/elegance" buzzwords, hedge words like "simply/effortlessly."
- **Spanish copy uses paisa "vos" voice** (Medellín local), not Spain or Mexico Spanish. Verb forms: `escribime`, `decime`, `contame`, `querés`, `podés`, `tenés`, `salgás`, `sentás`. Drop in occasional locally-coded words where natural: `paisa`, `tranqui`, `platica`, `datáfono`, `cédula`, `portería`, `supercomún`. Do not over-slang.
- **No decorative dingbats, emoji, eyebrow labels, arrows on links, or middle-dot separators** in the live design. Spanish prices and amounts use a period for thousands (`$45.000`, `4.000 COP`); English uses a comma.

Translatable strings live as keys in the `I18N` object inside the inline `<script>`. There is no separate strings file or CMS. Always update both `es` and `en` entries when adding or editing copy.

## What's NOT on the site (intentionally)

These were considered and explicitly removed/declined — don't add them back without asking:

- **No portfolio/gallery section.** `img1.webp` is one nail-art photo used as a single small nail in the hero, not a gallery. The user has explicitly declined adding a multi-photo gallery until there are 4-5+ real shots of finished nails.
- **No testimonials section.** Same reason — no real customer quotes to ship.
- **No Instagram links** anywhere (nav, footer, mobile FAB area all stripped).
- **No email link.** WhatsApp is the sole contact.
- **No phone-number display.** WhatsApp link only — visitors click through to chat, never see the phone number on the page.
- **No fabricated trust metrics** (client counts, star ratings, year-since claims). Honest factoids only.
- **No service-area map.** Coverage is stated in text (Poblado, Laureles, Envigado).

## Open loops

- `3d.html` and `chat.html` were checked in desktop Chrome and at 390px in an iframe, not on a real phone. The 3D page's no-WebGL and reduced-motion paths are untested.
- `color.html`, `zine.html` and `classic.html` have no `noindex`, so search engines can still list those older versions next to the home page.

- `laura-nails.webp` has a visible Gemini sparkle in its bottom right corner. The current crops hide it; replace the photo or keep that corner cropped.
- `zine.html` still shows flowers and stars in its marquee (CSS `::after`) and an "EST 2024" stamp, against the copy rules above.
- The FAQ says Laura does simple nail art only, but the hero photos in every design except `index.html` and `3d.html` show elaborate art. Swap in a photo of her own work when one exists.
- WhatsApp number changed to +57 300 6159715 on 2026-11-12, in all three HTML files.
