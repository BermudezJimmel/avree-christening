# Fill-in list (christening)

**This repo is public.** Anyone can read it, and git history keeps anything you commit. Do **not** put a phone number or private home address here.

Edit the `CONFIG` block (`<script>` near the bottom of `index.html`).

| Field | Now | Fill in |
|---|---|---|
| `start` | **DONE** - `2027-01-16T10:00:00+08:00` (Saturday, January 16, 2027, 10:00 AM, Philippine time) | Change here to move the date or time. The countdown, calendar buttons and reply text follow it |
| `events[0]` | **DONE** - Santa Krus Parish, Diocese of Novaliches, `time: "10:00 AM"`. `mapUrl` = https://maps.app.goo.gl/3WmakFAShv5BtNgM7. `note` = parking note (park at SM Caloocan). `walkUrl` = https://maps.app.goo.gl/eXvovzK2LuduwatG7 ("Walking guide from SM Caloocan" button) | Edit these fields to change the place, note or links |
| `events[1]` | **DONE** - "Then: Birthday reception", 11:00 AM to 1:00 PM, Jollibee Deparo Bagumbong Drive Thru, Deparo, Bagumbong, Caloocan City. `mapUrl` = https://maps.app.goo.gl/FkGZKejgkFxCSUES8. `note` = "There is parking, but it is limited." `routeUrl` = https://maps.app.goo.gl/UG4Tr5PFNZ6YyWk97 (button "Route from church to the reception") with `routeNote` (450 meters, walk or tricycle). Own calendar buttons use `startIso` / `endIso` | Copy of the birthday page facts. Change both pages together |
| `program` | **DONE** - 9:30 AM guests arrive, 10:00 AM ceremony, 11:00 AM birthday reception | Real times (format `9:30 AM`) |
| Music | **DONE** - YouTube video id `TCp-0kOHij8` (`MUSIC_ID` in the script). Loops. Starts when the guest opens the curtain. Small mute button top right. If YouTube is blocked, the page works without music | Change `MUSIC_ID` for another video |
| Gifts page | **DONE** - `images/gift-qr.png` (QR card only) with the line "Scan with your banking app" | Replace the PNG to change the QR. The repo is public, so the account name on the QR is public |
| `#gpAsk` block (HTML) | "Will you be our Ninong / Ninang for baby Avree?" with Yes / "If not, we understand" | Reword if you like. It uses the same reply buttons as the RSVP (`rsvpPhone`, `rsvpMessenger`, `rsvpViber`). Answers save to the Google Sheet (`SHEET_URL`). Messenger and Viber buttons stay as backup |
| `godNote` | Warm message | Change the words if you like |
| `rsvpNote` | "Please reply soon so we can prepare enough seats." | Add a real deadline date if you want one |
| `rsvpPhone`, `rsvpMessenger`, `rsvpViber` | empty (buttons hidden) | Only if you accept a public contact |
| `SHEET_URL` | **DONE** - set to the Apps Script `/exec` URL; replies are saved to the Google Sheet | Already filled in. Clear it to go back to the copy / text / Messenger / Viber flow. Setup steps are in `JIMAVI/sheets-rsvp/SETUP.md`, kept outside this public repo |

Plain HTML to edit by hand: `<noscript>` block (date, church, parking note, map links) and the `<meta>` tags in `<head>`. `og:url` and `og:image` already point to https://bermudezjimmel.github.io/avree-christening/.

Images: `images/og-image.png` is the link preview card (1200x630, text "Christening"). `images/avree-1.jpg` to `avree-8.jpg` are not added. Order is in `images/README.txt`.
