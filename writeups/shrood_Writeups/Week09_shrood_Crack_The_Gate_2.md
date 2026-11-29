# Crack the Gate 2

**Platform:** CyLab Security Academy (picoMini by CMU-Africa)
**Category:** Web Exploitation
**Difficulty:** Medium
**Author:** Yahaya Meddy
**Date completed:** 2026-11-29

## Challenge
"The login system has been upgraded with a basic rate-limiting mechanism that locks out repeated failed attempts from the same source. We've received a tip that the system might still trust user-controlled headers." Known email given (`ctf-player@cylabacademy.org`), plus a provided password list — objective is to bypass the rate limit and brute-force the login.

## Steps
1. Got the password list and tried running every entry through **Burp Suite Community's Intruder** first — hit the Community Edition's built-in attack throttle/limitation almost immediately, making a full brute-force run impractically slow.
2. Switched to `ffuf` for unthrottled brute-forcing instead.
3. First `ffuf` attempt posted form-urlencoded data to the bare root URL (`/`) — got zero results (0/20 shown after filtering), because the actual login endpoint lived at `/login`, not `/`.
4. Manually tested with `curl` against `/login` using form-urlencoded data — got `{"success":false,"error":"Invalid input types."}`, revealing the API actually expects **JSON**, not form-urlencoded data.
5. Switched `ffuf`'s content type and body to proper JSON (`-H "Content-Type: application/json"` with a JSON-formatted `-d` payload) and re-ran against `/login` — still filtered out all 20 results, this time using a text-based filter (`-fr "Invalid"`) instead of a status-code filter, since the actual failure signature wasn't yet confirmed by status code alone.
6. The challenge's own hint — "the system might still trust user-controlled headers" — pointed toward the real bypass mechanism: the rate-limiter was keying off the client-supplied `X-Forwarded-For` header instead of the actual TCP connection source, meaning the lockout could be defeated by spoofing a different fake IP on every single request.
7. Built two wordlists: `numbers.txt` full of random fake IPs (e.g. `152.12.198.44`, `201.244.67.11`, etc.) and the given `passwords.txt`. Ran `ffuf` in **pitchfork mode** so both lists are walked in lockstep (position 1 pulls an IP, position 2 pulls a password, one pair per request — not every combination):
   ```
   ffuf -X POST -u <login endpoint> \
     -H "Content-Type: application/json" \
     -H "X-Forwarded-For: FUZZ1" \
     -d '{"email":"ctf-player@...","password":"FUZZ2"}' \
     -w numbers.txt:FUZZ1 -w passwords.txt:FUZZ2 \
     -mode pitchfork -mc all
   ```
   `-mc all` was needed to actually see every status code, since the whole point was to watch most requests fail with `429 Too Many Requests` (confirming the rate limit was still biting attempts without a spoofed/rotated IP) while a handful of requests — the ones whose `X-Forwarded-For` value hadn't been "seen" yet by the limiter — slipped through.
8. One row in the output came back `200 OK` instead of `429`. That response contained the correct password, which was then used to log in manually through the browser with the known email, revealing the flag.

## Mistakes along the way
- Assumed the Community Edition of Burp Suite's Intruder would be fast enough for a full wordlist run — its deliberate throttling for non-Pro users made this impractical, costing time before switching tools.
- First `ffuf` run targeted the wrong URL path (`/` instead of `/login`) — got a clean-looking "0 results" output that looked like total failure, but was actually just hitting the wrong endpoint entirely.
- Assumed the login API accepted standard form-urlencoded POST data (the most common login format) — had to discover via a manual `curl` test that it strictly requires a JSON body instead, after getting a generic `"Invalid input types."` error that didn't immediately reveal the real cause.
- Filtering ffuf results by response status code (`-fc 401,403`) wasn't reliable here since the actual failure/success distinction lived in the response body/header behavior tied to the rate-limiting mechanism, not a simple fixed status code.

## Tools used
- Burp Suite Community (Intruder — abandoned due to throttling), `ffuf`, `curl`

## Lesson learned
- Rate-limiting implementations that key off a client-controlled header (like `X-Forwarded-For`) instead of the actual TCP connection source are trivially bypassable — just vary that header per request to make each attempt appear to come from a different source.
- `ffuf`'s **pitchfork mode** (`-mode pitchfork`) is the right tool when two wordlists need to be walked in lockstep (fake IP #1 paired with password #1, fake IP #2 with password #2, ...) instead of **clusterbomb** mode, which would try every IP against every password.
- `-mc all` matters when the "success" signal isn't a clean filtered-out default — here almost every request legitimately returned `429`, and the one `200 OK` needed to be visible, not filtered away by a narrow default match-code list.
- Don't assume a login API's request format — a generic error like `"Invalid input types."` can mean the content-type/body format is wrong entirely, not that credentials are wrong. Confirm the actual expected format with a manual `curl` test before trusting an automated tool's filtered-out "no hits" result.
- Burp Community Edition's Intruder throttling makes it impractical for real wordlist-sized brute-forcing in a CTF — `ffuf`/`hydra` are the better default choice when speed matters and Burp Pro isn't available.

## Flag
`academy{xff_byp4ss_brut3_bc44f3b7}`