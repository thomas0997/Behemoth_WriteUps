# Forbidden Paths

**Platform:** CyLab Security Academy (picoCTF 2022)
**Category:** Web Exploitation
**Difficulty:** Medium
**Author:** LT 'syreal' Jones
**Date completed:** 2026-11-29

## Challenge
Website files live in `/var/www/html/` and the flag is at `/flag.txt`, but the site filters **absolute** file paths. Goal: get past the filter to read the flag.

## Steps
1. Found a plain input form on the site that takes a filename to read/display.
2. Tried `flag.txt` directly — got a "none found" style response, since the file actually lives outside the web root (`/flag.txt`, not inside `/var/www/html/`), so a bare relative filename with no traversal couldn't reach it.
3. Tried an absolute path (`/etc/...`) — got a "not authorized" style response, confirming the filter specifically blocks paths that start with `/`.
4. Switched to a **relative path with directory traversal** instead of an absolute one: `../../../flag.txt`. Since the app reads files relative to its own working directory (`/var/www/html/`), walking up three directories with `../../../` reaches root, then back down to `/flag.txt` — all without the string ever starting with `/`, slipping past the filter.
5. This returned the flag.

## Mistakes along the way
- First guessed the flag might be reachable with just its bare filename (`flag.txt`), without accounting for the fact that it lives outside the app's working directory.
- Confirmed the filter's exact behavior (blocking leading `/`) by deliberately testing an absolute path first and reading the specific rejection message, rather than guessing what the filter checked.

## Tools used
- Browser (manual form submission only — no fuzzing/automation needed)

## Lesson learned
- A path filter that only checks for a leading `/` is trivially bypassed with relative traversal (`../../../target`) — blocking "absolute paths" says nothing about blocking `..` traversal.
- Testing the filter's exact rejection behavior first (what message/response you get when blocked) is faster than guessing bypass payloads blind — it tells you precisely what the filter is and isn't checking for.

## Flag
`academy{7h3_p47h_70_5ucc355_afd5d939}`