# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Single-file static marketing site for "Laura Nails" — in-home manicures/pedicures in Medellín. Bilingual: Spanish-default with an English toggle. **WhatsApp is the only contact channel** — no email, no contact form, no phone display, no social links anywhere on the site. Booking happens via WhatsApp deep links with language-aware pre-filled messages. There is no backend, no auth, no package manager, no build step.

Tracked files at the root:

- `index.html` — the whole site: HTML, inline CSS in `<style>`, inline JS in `<script>`. The "El mirador" design, live since 2026-12-24. See "Architecture" below.
- `laura-recorte.webp` — Laura cut out of `laura-abtme.webp` on a transparent background, so the salon behind her is gone (she works at the client's place). The only photo on the page.
- `og-image.jpg` — 1200×630 link-preview card in the same look. Never put a phone number on it; an earlier one printed an outdated number.
- `laura-abtme.webp`, `laura-nails.webp`, `img1.webp`, `service-*.jpg` — photos not used by the page, kept as originals. `laura-nails.webp` has a visible Gemini sparkle in its bottom right corner, and it and `img1.webp` show elaborate nail art Laura does not offer.

**One design only.** The user does not want a showcase or alternative designs in the repo (2026-12-24). Five earlier designs (`color`, `3d`, `chat`, `zine`, `classic`) and the showcase `disenos.html` were deleted; they are in git at commit `e74e0e5` (`git show e74e0e5:color.html`). The user dislikes cream + serif + terracotta pages.

`.remember/` (Claude Code memory), `py.log`/`py.err.log` (artifacts from the optional `python -m http.server`), and `img1.png` (uncompressed source for `img1.webp`) may exist locally but are not part of the site — safe to ignore.

## Commands

No `package.json`, no test runner, no linter, no build pipeline. To work on the site:

- **View locally:** open `index.html` directly in a browser (file://).
- **Optional local server** (only needed if you want HTTP semantics): `python -m http.server 8910` from the repo root.
- **Deploy:** GitHub Pages serves `main` automatically, about a minute after a push. There is no staging copy.
- **Screenshots:** headless Chrome on macOS will not go narrower than 500px, so test phone widths by loading the page in a 390px-wide `<iframe>`. Headless also does not tick main-thread transitions, so the FAQ looks stuck closed there; check it in a real browser.

## Architecture

The idea: after a manicure you hold your hand out against the view. The visitor paints four nails, picks a time of day, and that becomes the WhatsApp message.

- **Time of day lights the page.** `<html data-time="manana|tarde|noche">` sets every color except polish and skin. The tokens are registered with `@property`, so the browser fades between them. The first value is the real hour in Medellín (UTC-5), set in `<head>`. The hero control and the "por la …" choice in the closing sentence are the same setting.
- **Drawings are static inline SVG.** `#valley` (mountains, houses, Metrocable, towers, the Coltejer needle) and `#hand-art` were generated once and pasted in; they are reused with `<use>` lower down the page. Colors come from the CSS classes, not the paths.
- **The lacquer is raw WebGL2, no library.** Each nail has a float texture: rgb is color, alpha is thickness. `SPLAT` lays polish along a brush segment, `LEVEL` lets it flow flat, `SHADE` lights it with a reflection of the valley (`LIGHT` holds the colors per time of day). It only runs while polish is settling. `STROKE` draws the service brushstrokes, whose length is the service time.
- **Nail geometry** is in `NAILS` (position on the 860x900 hand) and `OUTLINE` (shape). The `.hit` buttons over the nails use the same numbers as inline percentages; change them together.
- **Tools match what Laura does** (full color, French tips, a simple line), per the FAQ. The polish colors are for playing; the message asks "¿Tenés algo parecido?" and never claims she stocks them.
- **`look()`** turns the painted nails into words from a coarse grid kept in JS. `after()` refreshes the recap, the links and the closing sentence, and must run after any change to the nails.
- **Strings:** `I18N` holds the main copy and `OWN` the rest (keys `m.*`), each with `es` and `en`. Elements opt in with `data-i18n` (text), `data-i18n-aria` (aria-label) or `data-i18n-alt` (alt). Spanish is always the default; `navigator.language` is ignored on purpose (user requirement). The choice is kept in `localStorage('lang')`.
- **WhatsApp links:** the number is in `WA_URL` in the script and in every fallback `href` (`https://wa.me/573006159715`, confirmed by the user 2026-12-24). `data-wa` links get a prefilled message in the active language from `data-wa-text-key`.
- **Motion:** one load moment (three nails get painted, the fourth is left bare with "Falta una. Pintala vos."). The service strokes paint in once, all at the same speed.
- **Fallbacks:** without WebGL the nails are flat SVG and a tap still colors them; without JavaScript the page is static and the links work; reduced motion skips the painting animation.
- Checked 2026-12-24 in Chrome and WebKit (Safari's engine) at 320 to 1920px. Not yet checked on a real phone.

## Prices are switched off (2026-11-15)

The user decided the site should not show prices. `<html data-prices="off">` controls it:

- CSS hides every element marked `data-price`.
- A `NO_PRICE` block in the script, near the top of the script, replaces the lines that quoted a price: the service buttons read "Consultar precio" / "Ask the price", the WhatsApp prefills ask for the price, the combo no longer names the saving, and `services.sub` gains "Los precios te los paso por WhatsApp."
- The real prices are still in the `I18N` object. To show them again, set `data-prices="on"`; the static HTML then briefly shows the no-price wording until the script runs.
- Do not add amounts back in new copy while this is off. My advice had been to keep prices (tourists trust a posted price); the user chose to remove them.

## Copy & voice

The brand voice is Laura speaking — a paisa from Medellín, casual and warm. Voice rules from explicit user feedback that must hold for any future edits:

- **No em dashes (—) anywhere on the rendered site, in either language.** Use commas, periods, "since," or "but" instead. (En dashes also avoided.) When translating EN content into ES (or vice versa), watch for em dashes that sneak in via translation — they're a common AI tell.
- **Be honest about capabilities.** Spanish is Laura's native language; English is in-progress with Google Translate as a helper. The site mentions this explicitly in the FAQ ("Google Translate y yo somos un buen equipo") and the about section ("Español, e inglés con ayudita de Translate"). Don't reintroduce confident bilingual claims.
- **No fabricated metrics.** No "+500 clients", no "4.9★ rating", no "since 2018". Laura's actual story is "paisa, 2 años haciendo uñas, friends + neighbors + tourists". The service times on the page (45 min to 2 hours) are real.
- **Avoid AI-sounding marketing patterns** in both languages: parallel triplets, "designed/curated/elevated," "comfort/experience/elegance" buzzwords, hedge words like "simply/effortlessly."
- **Spanish copy uses paisa "vos" voice** (Medellín local), not Spain or Mexico Spanish. Verb forms: `escribime`, `decime`, `contame`, `querés`, `podés`, `tenés`, `salgás`, `sentás`. Drop in occasional locally-coded words where natural: `paisa`, `tranqui`, `platica`, `datáfono`, `cédula`, `portería`, `supercomún`. Do not over-slang.
- **No decorative dingbats, emoji, eyebrow labels, arrows on links, or middle-dot separators** in the live design. Spanish prices and amounts use a period for thousands (`$45.000`, `4.000 COP`); English uses a comma.

Translatable strings live as keys in the `I18N` object inside the inline `<script>`. There is no separate strings file or CMS. Always update both `es` and `en` entries when adding or editing copy.

## What's NOT on the site (intentionally)

These were considered and explicitly removed/declined — don't add them back without asking:

- **No portfolio/gallery section.** The user has explicitly declined adding a multi-photo gallery until there are 4-5+ real shots of finished nails.
- **No testimonials section.** Same reason — no real customer quotes to ship.
- **No Instagram links** anywhere (nav, footer, mobile FAB area all stripped).
- **No email link.** WhatsApp is the sole contact.
- **No phone-number display.** WhatsApp link only — visitors click through to chat, never see the phone number on the page.
- **No fabricated trust metrics** (client counts, star ratings, year-since claims). Honest factoids only.
- **No service-area map.** Coverage is stated in text (Poblado, Laureles, Envigado).

## Open loops

- Checked in Chrome and WebKit, not yet on a real phone.
- Laura has not read the new lines written in her voice (the `OWN` strings), or confirmed that she takes evening visits, which the time picker offers.
