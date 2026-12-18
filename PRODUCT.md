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

- Static site (HTML/CSS/JS, no bundler) deployed on Vercel from the `develop` branch of `MyLendingPage-v2`.
- Static Russian mirror `ru/index.html` is generated from `index.html` and the `T` dictionary in `js/site.js` via `node tools/build-ru.mjs`.
- Routing configured in `vercel.json` (`cleanUrls: true`, `trailingSlash: false`):
  - `/` (EN) and `/ru` (RU mirror)
  - `/knight-hamster` (+ 308/permanent redirect `/knight-and-hamster` -> `/knight-hamster`), `/knight-hamster/play`, and `/knight-hamster/privacy-policy`
  - `/outpost-zero`, `/outpost-zero/play`, and `/outpost-zero/privacy-policy`
  - `/modular-arena-2` and `/modular-arena-2/privacy-policy`
  - `/cozy-fantasy` and `/cozy-fantasy/privacy-policy`
  - `/privacy` & `/privacy-policy` -> `/privacy-policy.html` (synced with `/knight-hamster/privacy-policy`)
  - `/terms` & `/terms-of-service` -> `/terms-of-service.html`
  - `/app-ads.txt`, `/sitemap.xml`, `/robots.txt`, `/404.html`, `/site.webmanifest`.

## Capabilities and Constraints

- Languages: English and Russian, switchable (`EN | RU` toggle + dedicated `/ru` SEO page; inner pages toggle `[data-lang]` CSS visibility via `/js/page.js`).
- Games to show (four flagship Android titles):
  - **The Knight and the Hamster** (`com.knighthamster.game`): action roguelite deckbuilder, Android, **released on Google Play** (`1.12.0` live/dev), offline single-player; own sumi-e page at `/knight-hamster`, HTML5 playable at `/knight-hamster/play`, and privacy policy at `/knight-hamster/privacy-policy`.
  - **Outpost Zero** (`com.qaymaqgames.outpostzero`): tactical squad survival / merge battler on a 5x7 grid, Android, **released on Google Play** (`0.2.7`), offline single-player; own sumi-e page at `/outpost-zero`, HTML5 playable at `/outpost-zero/play`, trailer, and privacy policy at `/outpost-zero/privacy-policy`.
  - **Modular Arena 2** (`com.qaymaqgames.modulararena2`): tactical cyberpunk-samurai mech auto-battler on a 7x5 grid, Android, **released on Google Play** (`1.0`), 7 languages, 13+; own sumi-e page at `/modular-arena-2` with trailer and 8-screen gallery, and sumi-e bilingual privacy policy at `/modular-arena-2/privacy-policy`.
  - **Cozy Fantasy: Merge Garden** (`com.qaymaqgames.cozyfantasy`): relaxing watercolor merge-3/5 puzzle across 8 islands, Android, 9 languages, 18+, **coming soon to Google Play**; own sumi-e page at `/cozy-fantasy` and privacy policy at `/cozy-fantasy/privacy-policy`.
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

## Typography & Status (2026-12-17)

1. Display headings, wordmark, and buttons use `Reggae One` (`400`, natural case), paired with `Zen Old Mincho` for body copy and `Yuji Boku` for Japanese seal characters.
2. Homepage showcase `#stack` lists all 4 games (`kh`, `oz`, `ma`, `cf`), with dynamic RU/EN shot swapping and bilingual inner pages (`vercel.json` + `sitemap.xml` synchronized).

## Accessibility & Inclusion

Motion-heavy by intent, so honor `prefers-reduced-motion` with a calm static version, keep the intro skippable, and keep all text and contacts readable without interaction.
