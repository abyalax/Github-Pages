# Weekly Schedule Planner — PWA

## Run locally

Service workers and install prompts require a secure context: use HTTPS in production or `localhost` for development. Do not open `index.html` directly with `file://`.

```bash
npx http-server . -p 4173
```

Then open `http://localhost:4173`.

## Included

- Web app manifest and installable standalone display mode.
- Service worker app-shell caching and offline navigation fallback.
- shadcn/ui-inspired Zinc design tokens and button styling, without a React/build dependency.
- Activity reminder permission button; a browser notification is raised about 5 minutes before today's scheduled activities.

## Notification limitation

These are **local page-driven reminders**, not server push. The page must be open (or active in a browser context that continues running timers) for reminders to be checked. Browsers may throttle timers in background tabs, and reminders will not reliably fire after the browser/app is fully closed. Reliable closed-app scheduled notifications require a backend that sends Web Push messages to the subscribed service worker; a service worker alone cannot wake itself at arbitrary clock times.

## Offline limitation

The app shell is cached for offline use. The original page uses Tailwind's CDN runtime and Google Fonts; the service worker attempts to cache those resources when online, but the visual layer may fall back to system fonts/styles if those external resources were not cached. For a fully self-contained production build, replace the CDN dependencies with locally bundled CSS/fonts.
