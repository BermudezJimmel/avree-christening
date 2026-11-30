# Fill-in list (christening)

**This repo is public.** Anyone can read it, and git history keeps anything you commit. Do **not** put a GCash number, GCash QR, phone number or private home address here.

Edit the `CONFIG` block (`<script>` near the bottom of `index.html`).

| Field | Now | Fill in |
|---|---|---|
| `start` | `2026-12-12T10:00:00+08:00` (placeholder) | Real date and binyag time, Philippine time (+08:00) |
| `events[0]` | "Your church name here", "Church address, City, Philippines" | Church name, address, map text (`mapQuery`), time |
| `program` | Sample times | Real times (format `9:30 AM`) |
| `godparents` | "Ninong name here", "Ninang name here" | Ninong and ninang names, one per line |
| `#gpAsk` block (HTML) | "Will you be our Ninong / Ninang for baby Avree?" with Yes / "If not, we understand" | Reword if you like. It uses the same reply buttons as the RSVP (`rsvpPhone`, `rsvpMessenger`, `rsvpViber`). Copy always works |
| `godNote` | Warm message | Change the words if you like |
| `rsvpNote` | "reply by December 1, 2026" | Real deadline |
| `rsvpPhone`, `rsvpMessenger`, `rsvpViber` | empty (buttons hidden) | Only if you accept a public contact |
| `SHEET_URL` | **DONE** - set to the Apps Script `/exec` URL; replies are saved to the Google Sheet | Already filled in. Clear it to go back to the copy / text / Messenger / Viber flow. Setup steps are in `JIMAVI/sheets-rsvp/SETUP.md`, kept outside this public repo |

Plain HTML to edit by hand: `<noscript>` block (date, church, deadline, contact line) and the `<meta>` tags in `<head>`. `og:url` and `og:image` already point to https://bermudezjimmel.github.io/avree-christening/.

Images: `images/og-image.png` is the link preview card (1200x630, text "Christening"). `images/avree-1.jpg` to `avree-7.jpg` are not added. Order is in `images/README.txt`.
