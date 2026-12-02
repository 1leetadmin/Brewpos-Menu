# BrewPOS online menu

The page customers open (from a printed QR code) to build an order while they
queue. Their phone then shows a 3-digit order number and a QR code that staff
scan at the counter. The till never goes online. See `docs/ONLINE_MENU.md` in
BrewPOS-Android / BrewPOS-Local-install-LAN-v1.

- `index.html` + `assets/`: the page, built with `npm run build:phone-menu`
  (from BrewPOS-Android `main`). Replace both when the page is rebuilt.
- `menu.json`: the menu. **The one here is a demo** and orders made with it
  will not scan on a till. Replace it with the file from the till:
  Settings > Advanced > Online features > Online menu > Download menu file.
  Upload a new one whenever the menu or prices change.

Hosting: GitHub Pages (Settings > Pages > Deploy from a branch > main / root).
GitHub Pages needs this repository to be public on a free GitHub plan.

## preview/

A preview of the next version of the page (accessibility and touch fixes,
2026-10-15) with the demo menu, at `.../Brewpos-Menu/preview/`. The live page
at the root is unchanged. Delete this folder once the fixes are merged and the
root page is updated.

## buzzer/

The customer buzzer page (a customer's phone shows their place in line and buzzes when the drink is ready),
at `.../Brewpos-Menu/buzzer/`. Built from BrewPOS-Local-install-LAN-v1 with `npm run build:buzzer`; copy the
contents of `dist-buzzer/` here. BrewPOS opens it by default, so nothing needs setting up on the till.
It holds no menu or shop data: everything it shows is inside the QR code a customer scans. Separate from the menu page
at the root, which it does not touch. See `docs/CUSTOMER_BUZZER.md` in BrewPOS-Local-install-LAN-v1.
