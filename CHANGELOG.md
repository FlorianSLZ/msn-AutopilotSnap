# Changelog

All notable changes to AutopilotSnap. Generated on every push to `main` by `scripts/release.mjs`.

## [2026.12.09.1] - 2026-12-09

### Changes

- Style: tint text selection in msnugget CI green

## [2026.12.03.1] - 2026-12-03

### Features

- Add self-hosted Umami analytics

### Documentation

- Mention self-hosted Umami in privacy texts

## [2026.10.22.2] - 2026-10-22

### Changes

- Chore: stop tracking CLAUDE.md and .gitignore

## [2026.10.22.1] - 2026-10-22

### Features

- Calendar versions (YYYY.MM.DD.N) stored in version.json

## [0.4.0] - 2026-10-22

### Features

- Add FAQ entries for corporate identifier, no-PowerShell and Get-AutopilotCSV

## [0.3.0] - 2026-10-22

### Features

- Keyworded subline and sameAs in JSON-LD

## [0.2.1] - 2026-10-22

### Fixes

- Push release tag explicitly; show version in footer

## [0.2.0] - 2026-10-22

### Features

- Version every push to main with changelog, tag and GitHub release

## [0.1.0] - 2026-10-22

First tracked release. Everything up to this point:

### Features

- Scan the Windows Autopilot Device Preparation QR code with the camera, or upload / drop images
- Batch mode: several images and devices in one CSV
- Review screen, send via share sheet (fallback: download plus `mailto:`), send-to-mobile dialog
- FAQ, how-to with screenshots, light/dark theme, msnugget branding and logo
- SEO: static fallback content, canonical, JSON-LD, robots.txt, sitemap.xml, llms.txt, FAQ on the home page
- Security headers and an enforced Content-Security-Policy; immutable caching for hashed assets

### Documentation

- README for end users, CLAUDE.md, credits to AutopilotQR (MIT)
