# Sysadmin Oracle

> *The ancient wisdom of IT support, distilled into a Magic 8-Ball.*

A single-page web app that delivers definitive, unimpeachable diagnoses for any sysadmin support ticket. Tap the ball. Receive truth. Close the ticket.

Built by the [PDQ](https://pdq.com) video team as a prop for [PDQ LIVE and the PDQ Hall of Fame](https://www.youtube.com/@PDQcom) — and yes, it also works on an NFC tag.

---

## How It Works

1. Load the page (or tap an NFC tag linked to it)
2. Hit **Consult Oracle** or tap the ball
3. Receive your diagnosis
4. Forward diagnosis to the user and mark ticket resolved

The oracle currently knows 15 root causes. It has never been wrong.

---

## NFC Setup

This page is designed to be written to an **NTAG215** tag (sticker, card, or coin) so any phone can tap it and get an instant diagnosis.

**What you need:**
- An NTAG215 tag (~$0.50 each, available in bulk on Amazon)
- An Android phone, or iPhone XR+ running iOS 14+
- [NFC Tools](https://www.wakdev.com/en/apps/nfc-tools.html) (free, iOS and Android)

**Steps:**
1. Open NFC Tools → **Write** → **Add a Record** → **URL/URI**
2. Enter the GitHub Pages URL for this repo
3. Tap **Write**, then hold your phone to the tag for ~1 second
4. Optional: tap **Protect** to lock the tag against overwrites

**Suggested placements:**
- Help desk monitor
- Inside the server room door
- On the communal printer (especially appropriate)
- Anywhere a user might wander and ask questions

---

## Deployment

This is a single static HTML file with no dependencies, build steps, or backend.

**GitHub Pages (recommended):**
1. Fork or clone this repo
2. Go to **Settings → Pages**
3. Set source to `main` branch, root folder (`/`)
4. Your URL will be `https://[your-org].github.io/sysadmin-oracle`

That URL is what you write to your NFC tag.

---

## Customization

Open `index.html` and find the `answers` and `tickets` arrays near the bottom of the `<script>` block. Both are plain JavaScript arrays — add, remove, or edit entries freely.

```js
const answers = [
  { short: "IT'S DNS", full: "It's DNS. It's always DNS." },
  // add your own...
];

const tickets = [
  "outlook won't send emails but can receive them",
  // add tickets from your own queue...
];
```

Short answers appear inside the ball window (keep them to 2–3 words or two short lines). Full answers appear in the diagnosis panel below.

---

## As Seen On

**PDQ LIVE** — the sysadmin show where real IT pros talk about real IT problems, and sometimes tap Magic 8-Balls for diagnostic advice.

→ [youtube.com/@PDQcom](https://www.youtube.com/@PDQcom)

---

## License

MIT. Use it, fork it, put it on a tag, give one to your users. The oracle asks for nothing in return except that you check the printer.
