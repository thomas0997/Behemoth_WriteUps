# Power Cookie

**Platform:** CyLab Security Academy (picoCTF 2022)
**Category:** Web Exploitation
**Difficulty:** Medium
**Author:** LT 'syreal' Jones
**Date completed:** 2026-11-29

## Challenge
"Can you get the flag?" — an "Online Gradebook" site with a "Continue as guest" button, and a `/check.php` endpoint gating access.

## Steps
1. Loaded the homepage — a "Secure Log In" page titled "Online Gradebook" with a single "Continue as guest" button, loading an external `guest.js` (and separately found `check.js` while poking around).
2. Read `check.js`'s source and found the button's handler:
   ```js
   function continueAsGuest()
   {
     window.location.href = '/check.php';
     document.cookie = "isAdmin=0";
   }
   ```
   This revealed both the cookie's **name** (`isAdmin`) and that the normal/legitimate flow sets it to `0` for a guest.
3. Confirmed the baseline behavior with `curl -H "Cookie: isAdmin=0"` against the root — got the normal login/guest page back, nothing special.
4. Since the client-side code openly sets `isAdmin` as a plain, unsigned cookie (no signature, no server-side session token tying it to anything), the obvious move was to just set it to `1` myself and hit `/check.php` directly, bypassing the UI entirely:
   ```bash
   curl http://chatelaine.cylabacademy.net:29671/check.php -H "Cookie: isAdmin=1"
   ```
5. This returned the flag directly in the response body.

## Mistakes along the way
- None really — the client-side JS handed over both the exact cookie name and its legitimate value in plain text, so there was no real trial-and-error needed once `check.js` was read. The only "test" step was confirming the baseline (`isAdmin=0`) behavior before flipping it.

## Tools used
- Browser dev tools / view-source (to find and read `check.js`), `curl`

## Lesson learned
- A client-side-only authorization flag (a plain cookie like `isAdmin=0/1` with no server-side signing or session validation) is trivially bypassable — the client can just set whatever value it wants, since nothing proves the cookie wasn't tampered with.
- Always check the page's JS source files directly (`view-source`, or just requesting `.js` files by name) — they often hand you the exact cookie/parameter names and legitimate values the app expects, turning a guessing game into a one-line `curl` with the flipped value.

## Flag
`academy{gr4d3_A_c00k13_2dd015a8}`