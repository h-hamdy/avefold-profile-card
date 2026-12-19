# Avefold Profile Card

[Live demo](https://h-hamdy.github.io/avefold-profile-card/) · [Houssam Hamdy’s website](https://houssamhamdy.com)

A responsive profile card for Houssam Hamdy, a software engineer in Casablanca, Morocco. Visitors can explore his technical skills and reach him by email or through his website.

## Features

- Expand the TypeScript, React, and NestJS badges to see how Houssam uses each technology.
- Switch between light and dark themes. The browser remembers the selection when local storage is available.
- Copy the email address or select it for manual copying if clipboard access is blocked.
- Scan the QR code to open the website on another device.
- Pet the pixel cat, which sleeps in dark mode. Reduced-motion preferences disable the animations and circular theme reveal.

## Run locally

The page uses semantic HTML, CSS, and vanilla JavaScript in `index.html`. The portrait, SVGs, fonts, and font licenses are in `assets/`. No package installation or build step is required.

From the repository root, start a local server with Python 3.

```sh
python3 -m http.server 5500 --bind 127.0.0.1
```

Open [the local preview](http://127.0.0.1:5500/). Press `Ctrl+C` in the terminal to stop the server.

## Verification

The local build was reviewed with Playwright in Chromium, Firefox, and WebKit. See [AGENTS.md](AGENTS.md) for the manual browser checklist.

| Area | Result |
| --- | --- |
| Layout | No horizontal overflow at 17 viewport sizes from 320 to 1440 CSS pixels, including portrait and landscape. |
| Interaction | Theme changes, reload persistence, skill disclosures, keyboard navigation, cat reactions, and reduced motion passed. |
| Contact | Chromium copied the correct address. All three engines passed the manual-copy fallback. The website returned HTTP 200 and the email link used the expected recipient. |
| QR code | Decoded to `https://houssamhamdy.com` in both themes at 320, 768, and 1440 pixels in all three engines. |
| Accessibility | Automated axe checks reported no violations at those sizes in either theme. Text contrast was at least 5:1 on the card. |
| Loading | All local assets loaded without browser console errors. |

These checks used browser emulation. Physical devices, screen readers, and delivery through a mail client were not tested.
