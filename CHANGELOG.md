# Changelog

<!-- Timeline:
     Sep 2023 – May 2025 : Next.js (original)
     May 2025 – May 2026 : Flutter Web (interim)
     May 2026 – now      : Plain HTML (GitHub Pages)
-->

## 2026-12-21

### Added
- Stack: Cloudflare Workers (Backend & Web tag, marquee, Backend & Integration service)
- Stack: new full-width "AI-assisted Dev" cell. Every day: Hermes, Claude Code, Claude Design. Also use: Zed, Antigravity, OpenCode, Codex, Gemini
- Brand logos for each AI tool, self-hosted in `assets/icons/` (recolored for the dark background: OpenCode, Zed, Hermes)

### Changed
- AI tools moved out of Design & Productivity into their own cell
- Service 06 "AI-assisted Dev Workflow" lists daily tools first
- ANAKING card: 500+ downloads

### Removed
- Elisoft from Experience

## 2026-12-19

### Changed
- Open source: flutter_corekit is now listed as antsf_flutter_corekit, linked to its pub.dev page

## 2026-12-18

### Added
- Project cards for RoRo Scanner (5K+ downloads, 4.2★) and JN Member (1K+ downloads, 4.5★), built at MGE for Prahu Hub
- Hero stats: 7+ → 9+ live products, 2K+ → 8K+ downloads
- Experience: Prahu Hub entry notes RoRo Scanner and JN Member were built at MGE, Prahu Hub's vendor, before its IT division moved in-house
- Open source: added pub.dev packages widget_to_img and save_to_dir; flutter_notification_wrapper now links to its pub.dev page; dropped an older repo
- Stack and services: Claude AI → Claude Code, to match the GitHub profile

## 2026-12-17

### Changed
- Project cards: real Play Store names (Driver Hub, Trantara, Ant POS, ANAKING, Tambal Ban Online, Draiv Stock, LoundryGo), category line, Prahu Hub / Client / Own product label, "View on Play Store" hint, reordered strongest first
- Hero: one line on who I help, third stat AI Workflow → 2K+ downloads, brighter gray words, badge says freelance & full-time
- Marquee: Swift Learning → Riverpod
- Experience: Prahu Hub bullet names shipped apps; freelance bullet wording fixed
- Stack: Swift ↗ → Swift (learning)
- About: AI Orchestrator line now names Rumah Kaca
- Contact: email shown as text, clearer intro line
- Page title and meta description/og tags

### Added
- "Building now" section (Rumah Kaca, Expense)
- "Open source" list (flutter_corekit, antsf_flutter_starter, flutter_notification_wrapper)
- Mobile menu button
- Custom cursor hidden on touch screens; reduced-motion support

### Fixed
- Removed `<base target="_blank">` so in-page links (Hire Me, nav) stay in the same tab
- Mobile hero no longer leaves a large empty space above the headline

## 2026-05-19

### Changed
- Projects section: sticky horizontal scroll → 3-column grid with alternating reveal-left/reveal-right
- Projects wrapped in proper section dengan bento grid (lalu di-revert balik ke 3-kolom)
- Nav link urutan disesuaikan
- Logistics & POS: Flutter → Kotlin / Jetpack Compose
- Tire Repair Locator: Flutter → Kotlin XML
- Ferry: deskripsi Indonesia → English ringkas; highlight diganti
- Anaking: rename jadi "Parenting Platform", label Flutter dihapus, deskripsi diringkas ke English
- Footer: tahun di-fix ke 2026, tagline jadi "Built with fun"
- Stats: live products 6 → 7
- Freelance bullets ke English

### Added
- Experience entry: Freelance 2019–2021 (Web Developer & UI/UX)
- Project cards jadi clickable link ke Play Store
- Highlight card (border accent) untuk Ferry, POS, Logistics, Anaking
- Highlight (bold) di semua deskripsi project; Elisoft end-to-end highlight
- Animasi `reveal-right` (geser dari kanan)
- Anaking project dengan deskripsi lengkap
- React, Next.js, Tailwind di section About, Services, dan Tech Stack

### Fixed
- Hero padding-top 100px biar badge gak ketimpa nav sticky
- Title overflow di mobile: kecilin clamp font hero & section
- Mobile: projects jadi 1-kolom, fix contact overflow
- HTML entity & indentasi dirapihin

### Removed
- Horizontal scroll JS (sticky-scroll, project-spacer, projectsTrack logic)
- Sticky scroll CSS classes
- Next.js dependencies dan config
- Old components (About, Contact, Hero, Navbar, Work TSX)
- Tailwind, PostCSS, ESLint, TypeScript config

## 2026-05-18

### Added
- Portfolio HTML awal (Next.js → plain HTML)
- Custom cursor, progress bar, scroll reveal, marquee
- Deploy ke GitHub Pages

### Previous Versions (no longer in repo)

| Period       | Platform   | Description         |
|--------------|------------|---------------------|
| Sep 2023 – May 2025 | Next.js    | Original portfolio |
| May 2025 – May 2026 | Flutter Web | Interim version   |
