# login

**Platform:** CyLab Security Academy (picoMini by redpwn)
**Category:** Web Exploitation
**Difficulty:** Medium
**Author:** BrownieInMotion
**Date completed:** 2026-11-29

## Challenge
"My dog-sitter's brother made this website but I can't get in; can you help?" — a login page at `login.mars.cylabacademy.net`.

## Steps
1. Viewed the page source and found the client-side JS responsible for validating the login form — a minified IIFE handling the form's `submit` event.
2. Found the minified script contained the entire validation logic client-side:
   ```js
   (async()=>{await new Promise((e=>window.addEventListener("load",e))),document.querySelector("form").addEventListener("submit",(e=>{e.preventDefault();const r={u:"input[name=username]",p:"input[name=password]"},t={};for(const e in r)t[e]=btoa(document.querySelector(r[e]).value).replace(/=/g,"");return"YWRtaW4"!==t.u?alert("Incorrect Username"):"cGljb0NURns1M3J2M3JfNTNydjNyXzUzcnYzcl81M3J2M3JfNTNydjNyfQ"!==t.p?alert("Incorrect Password"):void alert(`Correct Password! Your flag is ${atob(t.p)}.`)}))})();
   ```
   Reading through it: the form base64-encodes whatever you type for username/password (`btoa()`, with padding `=` stripped) and compares the result against two hardcoded base64 strings. The password's hardcoded value is literally the flag itself, base64-encoded (`atob(t.p)` is shown directly in the success alert).
3. Since the "correct" values were just hardcoded base64 strings sitting in the client-side script, no login attempt was even necessary — just decode the password string directly:
   ```bash
   echo cGljb0NURns1M3J2M3JfNTNydjNyXzUzcnYzcl81M3J2M3JfNTNydjNyfQ | base64 -d
   ```
   Output: `picoCTF{53rv3r_53rv3r_53rv3r_53rv3r_53rv3r}`
4. Flag confirmed correct — no need to even decode the username or actually submit the form.

## Mistakes along the way
- None — the validation logic being entirely client-side and visible in plain JS meant there was nothing to brute-force or bypass; reading the script handed over the answer directly.

## Tools used
- Browser dev tools / view-source, `base64 -d`

## Lesson learned
- Client-side-only "validation" that does the entire comparison (and in this case, even stores the literal flag) in JavaScript the browser downloads and executes is never actually secure — anything sent to the client can be read by the client. Always check page source/JS first before trying to brute-force a login form; sometimes the answer is just sitting there in plaintext (or in this case, one base64 decode away).

## Flag
`picoCTF{53rv3r_53rv3r_53rv3r_53rv3r_53rv3r}`