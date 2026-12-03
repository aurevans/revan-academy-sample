# Revan Academy — Sample Landing Page

A single-file sample landing page for a fictional coaching centre in Delhi, built by [Aurevans](https://linktr.ee/aurevans).

> **Revan Academy is a fictional centre.** Nothing on this page describes a real business. It is a portfolio sample demonstrating a clean, mobile-first landing page with a working enquiry form pattern.

## What this is

- One file: `index.html` (inline CSS + vanilla JS, no build step, no dependencies)
- Logo: `revan.png`
- Font: DM Sans (Google Fonts) with a system sans-serif fallback
- Responsive from 360px to 1440px
- Accessible: semantic HTML, single `h1`, visible focus states, WCAG AA contrast, `prefers-reduced-motion` respected
- Form: client-side validation, honeypot spam trap, no cookies, no tracking scripts

## Run locally

```bash
python3 -m http.server 3008
```

Then open <http://localhost:3008>.

## The form

`WEBHOOK_URL` is left as `"[WEBHOOK URL]"` on purpose. While it still contains a bracket, the form runs in **demo mode**: it validates input and shows a note instead of sending anything. Replace the constant with your endpoint to go live.

Expected JSON payload:

```json
{
  "name": "...",
  "class": "9 | 10 | 11 | 12",
  "phone": "...",
  "email": "...",
  "time": "morning | evening",
  "page": "...",
  "timestamp": "..."
}
```

## Placeholders to replace

- `[WEBHOOK URL]` — form endpoint in `index.html`
- `[to be confirmed by the centre]` — five FAQ answers that need real facts
- FAQ copy in general — fees, batch size, enrolment and missed-class policy

## Licence

© 2026 Aurevans. Sample landing page for demonstration only. Revan Academy is a fictional centre. All rights reserved.
