# RIZEN-YTTOOLS

A Chromium Manifest V3 extension that adds YouTube-focused viewing, customization, playback, and offline-library tools.

> **Version:** 1.1.1  
> **Developer:** ANUNAY SRIVASTAVA

## Features

- Ad and tracking-request filtering using Manifest V3 Declarative Net Request rules.
- Cosmetic filtering for selected YouTube promotional elements.
- Ambient Mode with configurable glow, colors, and display preferences.
- Background-play continuity and media-session controls where supported by the browser.
- Picture-in-Picture support.
- Local Offline Vault for saved metadata, thumbnails, notes, and captions.
- Smart Downloads queue with local preference scoring.
- Custom themes, layout controls, playback preferences, and keyboard shortcuts.

Some YouTube ads, creator-read sponsorships, and server-inserted ads may not be removable. Browser and YouTube changes can affect compatibility.

## Install for development

1. Download or clone this repository.
2. Open your Chromium-based browser's extensions page.
3. Enable **Developer mode**.
4. Choose **Load unpacked**.
5. Select the `RIZEN-YTTOOLS` project folder.

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Alt + A` | Toggle Ambient Mode |
| `Alt + P` | Toggle Picture-in-Picture |
| `Alt + R` | Open the Studio Side Panel |
| `Alt + S` | Save the current video to the Offline Vault |

Shortcuts can be changed in the browser's extension-shortcuts settings.

## API keys and external services

This project does not require a developer API key, paid API subscription, or a `.env` file in its current form.

The extension does use YouTube-owned page and thumbnail endpoints at runtime because those are required for its YouTube features. These public service URLs are not secret credentials and must remain in the source for the extension to work. No private developer API keys or private service URLs were found in the supplied archive during the repository preparation scan.

Do not commit API keys, passwords, access tokens, cookies, private endpoints, or personal data if you add integrations later. Store secrets outside the repository and never put private keys in browser-extension code: anything shipped to a user's browser can be inspected.

## Privacy notes

- Extension settings and Offline Vault data are designed to be stored locally in the browser.
- YouTube pages and YouTube thumbnail/media services are contacted as part of normal extension operation.
- Review the permissions in `manifest.json` before installing and only use the extension if you trust its source.

## Project structure

- `background/` — extension service worker
- `content/` — YouTube page integration and styling
- `icons/` — extension icons
- `library/` — Offline Vault interface
- `options/` — settings and customization page
- `popup/` — toolbar popup
- `rules/` — Declarative Net Request rules
- `shared/` — shared defaults and local database helpers
- `sidepanel/` — browser side panel

## License

No license has been added yet. All rights remain with the project owner unless a license is added explicitly.
