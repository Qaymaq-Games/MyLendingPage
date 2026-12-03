# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

- Players and curious visitors who heard of a Qaymaq game (store page, social link, word of mouth) and want to see what else the studio makes and what is coming next.
- Business contacts: publishers, partners, platforms and press who need to understand the studio fast and write to it.

## Product Purpose

The studio website of Qaymaq Games, MChJ, an independent game studio in the Samarkand Region, Uzbekistan. It exists so that visitors (1) learn about the studio's games and releases, (2) write to the studio, and (3) remember the studio. Success is a visitor who leaves knowing the games, knowing how to reach the team, and able to describe the site an hour later.

## Positioning

A small Uzbek indie studio whose identity is a one-eyed ninja cat in a sumi-e ink world: "Small ideas, big worlds." The site itself should feel like a piece of the studio's craft (interactive, playable), not a business card.

## Operating Context

- Static site (HTML/CSS/JS, no bundler) deployed on Vercel from the `develop` branch of `MyLendingPage-v2` (live commit `f9c51f8` checked on 2026-12-02).
- Static Russian mirror `ru/index.html` is generated from `index.html` and the `T` dictionary in `js/site.js` via `node tools/build-ru.mjs`.
- Routing configured in `vercel.json` (`cleanUrls: true`, `trailingSlash: false`):
  - `/` (EN) and `/ru` (RU mirror)
  - `/knight-hamster` (+ 308/permanent redirect `/knight-and-hamster` -> `/knight-hamster`) and `/knight-hamster/privacy-policy`
  - `/outpost-zero` and `/outpost-zero/privacy-policy`
  - `/modular-arena-2` and `/modular-arena-2/privacy-policy`
  - `/privacy` & `/privacy-policy` -> `/privacy-policy.html` (synced with `/knight-hamster/privacy-policy`)
  - `/terms` & `/terms-of-service` -> `/terms-of-service.html`
  - `/app-ads.txt`, `/sitemap.xml`, `/robots.txt`, `/404.html`, `/site.webmanifest`.

## Capabilities and Constraints

- Languages: English and Russian, switchable (`EN | RU` toggle + dedicated `/ru` SEO page; inner pages toggle `[data-lang]` CSS visibility via `/js/page.js`).
- Games to show (three flagship Android titles):
  - **The Knight and the Hamster** (`com.knighthamster.game`): action roguelite deckbuilder, Android, **released on Google Play** (`1.9.14`, `v2.0` in dev), offline single-player; own sumi-e page at `/knight-hamster` with inline trailer, 8-screen gallery, and privacy policy at `/knight-hamster/privacy-policy`.
  - **Outpost Zero** (`com.qaymaqgames.outpostzero`): tactical squad survival / merge battler on a 5x7 grid, Android, offline single-player; own sumi-e page at `/outpost-zero` and privacy policy at `/outpost-zero/privacy-policy`. **Note:** `0.1.0` went live on Google Play on 2026-12-01 (`0.2.3` with Billing/Firebase/PGS in prep); site status and store link still need updating from "Coming soon".
  - **Modular Arena 2** (`com.qaymaqgames.modulararena2`): tactical cyberpunk-samurai mech auto-battler on a 7x5 grid, Android, 7 languages, 13+; own sumi-e page at `/modular-arena-2` with trailer and 8-screen gallery, and sumi-e bilingual privacy policy at `/modular-arena-2/privacy-policy`. **Note:** `1.0` (`v11`) went live on Google Play on 2026-11-28; site status and store link still need updating from "Coming soon".
- An interactive sumi-e leaf-slashing mini-game featuring the cat mascot (`#play`) replaces the legacy Pac-Man game.
- Contacts: `contact@qaymaqgames.com` (business, partnerships, publishing), `support@qaymaqgames.com` (player support and data requests). The phone number is not published on the site (owner request, 2026-10-17).
- Undecided: social links, team/hiring content, store links beyond Google Play, playable HTML5 demos (`/play`).

## Brand Commitments

- Name: Qaymaq Games (wordmark "QAY MAQ", with "GAMES"); legal name Qaymaq Games, MChJ (D-U-N-S `933906925`).
- Logo: black cat head with a white eyepatch and a diagonal X strap, wrapped by a red ink swirl; heavy condensed wordmark.
- Logo motion (katana intro gate in `js/site.js`): an eye appears, a red crosshair locks on, a red katana slash reveals the head, a red swirl spirals in with sparks, QAY MAQ slams in, GAMES fades in red, and the night gate splits diagonally.
- Key art: sumi-e ink landscape on rice paper (`/assets/site/range.webp`, `pagoda.webp`, `cliff.webp`, `pine.webp`, procedural brush sun `#sun`, drifting mist, falling red leaves, red seal with 猫, tagline "SMALL IDEAS BIG WORLDS", subline "INDIE GAMES FOR MOBILE & PC").

## Evidence on Hand

- Site layers & OG: `/assets/site/range.webp`, `pagoda.webp`, `cliff.webp`, `pine.webp`, `og-image.jpg`, `/assets/site/icons/`.
- Knight & Hamster: `/assets/site/kh_icon.webp`, `kh_feat.webp`, `kh2_en_01..08.webp`, `kh2_ru_01..08.webp`, `/assets/knight-hamster/trailer.mp4`, `feature-graphic-1024x500.jpg`.
- Outpost Zero: `/assets/outpost-zero/icon.png`, `01_battle_lava.png` .. `08_victory_reward.png`. *(Promo video `horizontal_en_1920x1080.mp4` exists in `E:\LastHaven_Godot_Project\design\store_video\` and is not yet added to the site.)*
- Modular Arena 2: `/assets/site/ma2_icon.webp`, `ma2_feat.webp`, `ma2_en_01..08.webp`, `ma2_ru_01..08.webp`, `/assets/modular-arena-2/trailer.mp4`, `feature-graphic-1024x500.jpg`, `icon-512.png`.
- No testimonials, download counts, ratings, press quotes, team photos or founding date are on hand; do not invent them.

## Product Principles

1. The site is a playable piece of the studio's world, not a brochure.
2. Every game gets an honest status synced with Google Play (out now with store link, or coming soon).
3. Contact is always one step away and readable as plain text.
4. Keep EN/RU copy, SEO metadata, legal disclosures, and product pages aligned across every deploy.

## Pending Website Sync & Cleanup Plan (from 2026-12-02 Audit)

1. Update **Modular Arena 2** and **Outpost Zero** across `index.html`, `ru/index.html`, `js/site.js`, `/modular-arena-2/index.html`, and `/outpost-zero/index.html` from "Coming soon" to "Out now" with Google Play links (`com.qaymaqgames.modulararena2` and `com.qaymaqgames.outpostzero`).
2. Remove leftover sealed-project / Doom's Day copy: `<meta name="description">` in `index.html`, `"Three games. One under seal."` / `"The leaf game below holds the key"` in `index.html` + `js/site.js`, and dead `#secret` / `#dd-title` handlers in `js/site.js`.
3. Fix the language-toggle image/alt sync race in `js/site.js` (`showShots`) so switching `RU <-> EN` never leaves stale Russian screenshot alts or frames.
4. Prepare Outpost Zero `0.2.3` updates: add trailer to `/assets/outpost-zero/`, update `outpost-zero/index.html` language list to 7 languages, and expand `outpost-zero/privacy-policy.html` for Firebase Analytics, Google Play Billing, Play Games Services, and US States UMP prior to `0.2.3` rollout.
5. Refresh `lastmod` dates in `sitemap.xml` and consider migrating `terms/index.html` & `terms-of-service.html` to the sumi-e design.

## Accessibility & Inclusion

Motion-heavy by intent, so honor `prefers-reduced-motion` with a calm static version, keep the intro skippable, and keep all text and contacts readable without interaction.
