# Daymark Calendar

Daymark is a modern clinic scheduling experience built to make staff calendars and patient self-booking feel effortless.

## Included

- Responsive weekly calendar with mobile agenda view
- Fast appointment creation, search, detail view, and drag-to-reschedule
- Three-step public booking flow with device-local demo persistence
- Standalone booking URL and responsive iframe embed
- Integration center for Google, Outlook, Apple, Zapier, Make, and Slack
- Webhook configuration surface with standard appointment, client, waitlist, and payment events
- SEO metadata, JSON-LD, sitemap, robots.txt, social card, and custom 404
- WCAG-oriented keyboard navigation, touch targets, contrast, and reduced-motion handling

## Local development

```sh
npm install
npm run dev
```

Production build:

```sh
npm run build
```

## Deployment

The static `dist` output is configured for Cloudflare Pages through `wrangler.toml`.

## Production notes

This repository is a high-fidelity frontend product prototype. The webhook screen, booking persistence, patient records, payments, authentication, and regulatory controls require a production API and secure data layer before handling real patient information.
