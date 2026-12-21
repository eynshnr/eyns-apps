# EYNS Business Management Solutions (EYNS BMS)


Staff-only apps for EYNS Hotel & Restaurant, served by GitHub Pages at https://eynshnr.github.io/eyns-apps/
The public pages (menu, catering info, room rates) live in the eyns-menu repo.

## What is where

| Path | What it is |
|---|---|
| `index.html` | Opening the site address goes straight to the apps home |
| `apps.html` | Apps home and staff sign-in |
| `pos.html` | POS: orders, hotel rooms, cash, end of day, client A/R, events board |
| `catering.html` | Events Builder: quotes, BEO, SOA, equipment, services catalog |
| `employee.html` | Staff app: timesheets and payroll |
| `portal.html` | Employee portal: clock in, equipment release and return |
| `order.html` | Order pad: waiters take table, room-service and take-out orders on a phone; the POS till accepts them |
| `sw.js` | Keeps an offline copy of the apps on each device (must stay in this top folder) |
| `assets/manifests/` | Home-screen install settings for the POS, the apps home and the Staff app |
| `assets/icons/` | Home-screen icons |
| `assets/` | Logo and sign-in photos |

The pages stay in the top folder because installed home-screen apps open them by these exact addresses.
The data is in Google Sheets, reached through three Google Apps Script scripts that are kept outside GitHub.
