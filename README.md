# SwiftTail — EMILY UI POC (Static HTML/CSS)

Repo name suggestion: **`swifttail-emily-ui-poc`**

This is a **static UI proof-of-concept** for SwiftTail’s chat-based Private Flight Advisor, **EMILY**. It’s intentionally **no-backend** and **no-JS** so your dev can rebuild it in any stack.

## What’s included
- **Chat UI start screen** for EMILY
- **Quick-start chips** (non-functional placeholders)
- **Lead Qualification card** (contact + budget + consent)
- **Trip Details card** (route, dates/times, pax, baggage/pets, aircraft preference)
- **Broker Trip Packet preview** (copy/paste format to send to brokers)
- Simple **Sign in / Sign up** pages

## Start-screen copy (recommended)
**Headline:** `EMILY — your AI Private Flight Advisor`

**Subtext:**
> Tell Emily your trip details and she’ll help estimate options and prepare a request you can send to a licensed charter broker for booking.

## Suggested quick-start chips
- Get a price estimate
- Request quotes to book
- Business trip
- Leisure getaway
- Multi-city
- Flying with pets

## MVP conversation flow (Jan 2026 test)
1. **Intent**: business vs leisure (plus route)
2. **Minimum trip details**: from/to, dates, time windows, pax
3. **Value moment**: show a rough estimate range + aircraft class recommendation (ex: light vs midsize)
4. **Lead capture**: request **USA phone (required)** + consent
5. **Generate broker packet**: clean summary + notes
6. **Handoff**: send to broker channel (email/CRM/API)

## Dev notes (important)
- **Validate U.S. phone** (E.164, SMS verification).
- Keep the UI **bug-free**: test on desktop + mobile.
- Add automated checks:
  - Form validation (required fields)
  - Accessibility (keyboard focus, labels)
  - Cross-browser (Chrome/Safari/Edge)

## File structure
- `index.html` — Chat + lead + trip + broker packet
- `signin.html` — Sign in (static)
- `signup.html` — Sign up (static)
- `styles.css` — Grayscale high-contrast styling

## Run locally
Open `index.html` in your browser.

---
**Disclaimer:** SwiftTail is a technology platform and does not operate aircraft or sell air transportation. Booking and final quotes are handled by licensed charter brokers/operators.
