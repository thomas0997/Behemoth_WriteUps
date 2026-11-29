# picobrowser

**Platform:** CyLab Security Academy (picoCTF 2019)
**Category:** Web Exploitation
**Difficulty:** Medium
**Author:** Archit
**Date completed:** 2026-11-29

## Challenge
"This website can be rendered only by picobrowser, go and catch the flag!"

## Steps
1. Visited the site in a normal browser (Firefox) — got rejected with an error message that directly echoed back the exact `User-Agent` string it saw: *"You're not picobrowser! Mozilla/5.0 (X11; Linux x86_64; rv:140.0) Gecko/20100101 Firefox/140.0"*. This confirmed the check was purely based on the `User-Agent` header.
2. First tried `curl` while manually re-sending the same real Firefox User-Agent string, just to confirm `curl` could reach the endpoint and replicate the same rejection:
   ```bash
   curl http://xebec.cylabacademy.net:23376/flag -H "User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:140.0) Gecko/20100101 Firefox/140.0"
   ```
   Got the same rejection back — confirmed curl was correctly sending the header and reaching the real endpoint.
3. Realized the check wasn't looking for "any mobile/different browser" — it was looking for a User-Agent that literally contains/equals the name `"picobrowser"` (a fictional browser invented for the challenge, not a real one with a real UA string to look up).
4. Set the User-Agent to just `picobrowser` directly:
   ```bash
   curl http://xebec.cylabacademy.net:23376/flag -H "User-Agent: picobrowser"
   ```
5. This returned the flag directly in the response body.

## Mistakes along the way
- Minor syntax slip-ups while building the curl command: forgetting the `-H` flag initially (causing the header text to be misread as another URL argument), using curly/smart quotes (`“` `”`) instead of straight quotes (which `curl` doesn't accept), and typing `Curl` capitalized (Linux commands are case-sensitive, so this fails as "command not found").
- Briefly assumed the fix might require impersonating a specific real mobile browser or device, rather than realizing the server was checking for a literal, made-up string (`picobrowser`) that was named directly in both the challenge title and the rejection message.

## Tools used
- Browser, `curl`

## Lesson learned
- Not every "wrong browser" check is really about browser/OS fingerprinting — sometimes the check is dead simple (string match on the `User-Agent` header), and the exact string needed is hiding in the challenge name or the rejection message itself.
- When a server error message echoes back something you sent (like your own User-Agent), that's a direct signal of exactly what the server is inspecting — use it to confirm you're modifying the right thing before guessing further.
- Common curl syntax trip-ups to watch for in a live competition: missing `-H` before a header string, auto-corrected curly quotes instead of straight quotes, and case-sensitive command names.

## Flag
`academy{p1c0_s3cr3t_ag3nt_6c082f1c}`