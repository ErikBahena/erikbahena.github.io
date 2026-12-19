# Embeddable HLS video player

Erik Bahena co-led the ground-up rewrite of Invintus Media's embeddable HLS video player, now the production player on public-sector websites, and led its accessibility remediation toward WCAG 2.1 AA.

- Role: Co-lead of the rewrite, with a colleague; led the accessibility remediation
- Dates: Player work since 2022; rewrite from September 2025, in production since June 2026
- Stack: React, XState, hls.js, TypeScript (strict), Shadow DOM, Vite
- Status: Production
- Proof: Private employer code

## The problem

Government and public-sector organizations embed the player in their own websites to stream meetings live and on demand. An embedded player lives inside someone else's page, so the host page's CSS can break it, and it has to work for every visitor: people on slow connections, keyboard and screen-reader users, deaf and hard-of-hearing viewers who rely on captions, and blind and low-vision viewers.

## What Erik built

Erik co-led the ground-up rewrite of the player with a colleague. The new player is built with React, XState, hls.js, strict TypeScript, Shadow DOM and Vite, and it is now the production player. XState models playback as explicit state machines, hls.js plays HLS in browsers that lack native support, and Shadow DOM keeps the host page's styles out of the player.

Around the rewrite he built:

- **Accessibility:** he led the player's accessibility remediation toward WCAG 2.1 AA, and built audio-description playback for blind and low-vision viewers.
- **Clips and scrubbing:** browser-side video clipping and MP4 download (frame-accurate, no server transcode) and fast HLS thumbnail scrubbing. The clipping runs on his open-source library, [toMp4.js](https://erikbahena.github.io/work/tomp4).
- **Theme Builder:** a customer-facing Theme Builder for the embeddable player, with design-token theming across the shadow-DOM boundary, a live preview on the real player, and safe bulk application across a customer's players.
- **Video ads:** the player's client-side VMAP/VAST ad system: pre-, mid- and post-roll ads with skip, click-through and quartile tracking.
- **Earlier player work (2022 to 2024):** viewer analytics, live/break state handling and adaptive quality selection.

## Results

- The rewritten player is the production player on public-sector websites.
- Accessibility remediation toward WCAG 2.1 AA, with audio-description playback for blind and low-vision viewers.
- Clips are cut and downloaded in the viewer's browser, with no server transcode.

## Hard parts and decisions

### Living inside someone else's page

Shadow DOM isolates the player from the host page's CSS, which also blocks the host page from styling it on purpose. The Theme Builder answers that: customers theme the player through design tokens that cross the shadow-DOM boundary, preview the result on the real player, and apply it safely to all their players at once.

### Accessibility described as it is

This page says "remediation toward WCAG 2.1 AA" because that is what was done; no third-party audit has certified conformance. A colleague made further accessibility fixes after the remediation Erik led.

## Links

- [Invintus Media](https://www.invintus.com/)

## Related work

- [toMp4.js](https://erikbahena.github.io/work/tomp4)
- [Live AI captioning and speech recognition](https://erikbahena.github.io/work/live-ai-captioning)

Canonical URL: https://erikbahena.github.io/work/accessible-hls-player
Last updated: 2026-12-18
