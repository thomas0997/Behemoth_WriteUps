# SQLiLite

**Platform:** CyLab Security Academy (picoCTF 2022)
**Category:** Web Exploitation
**Difficulty:** Medium
**Author:** Mubarak Mikail
**Date completed:** 2026-11-29

## Challenge
"Can you login to this website?" — a simple login form, with the page itself confirming the actual SQL query being run against your input (useful for seeing exactly how the injection lands).

## Steps
1. Tried a classic SQL injection bypass in the username field: `admin' OR '1'='1';` with password `admin`. The page echoed back the constructed query:
   ```sql
   SELECT * FROM users WHERE name='admin' OR '1'='1';' AND password='admin'
   ```
   and confirmed **"Logged in!"** — the `OR '1'='1'` makes the `WHERE` clause always true, bypassing the actual password check.
2. The page then said: *"But can you see the flag, it is in plain sight."* — read this as a literal hint rather than a riddle to overthink.
3. First (unnecessary) detour: tried swapping the password field for a PHP snippet (`<?php echo "Hello"; ?>`) to test if PHP code might get executed/reflected somewhere — same "Logged in!" result, no PHP execution, just confirmed the injection still worked regardless of the password field's content since the username-side `OR '1'='1'` already made the query match.
4. Tried `curl`-ing the page directly, expecting the flag to be in the raw response — not found by eye.
5. Switched to view-source (**Ctrl+U**) on the logged-in page instead of just reading the rendered page — found the flag sitting directly in the HTML source, not visible in the normal rendered view (likely hidden via CSS, an HTML comment, or simply not displayed inline but present in the markup).
6. Flag confirmed correct.

## Mistakes along the way
- Spent a step testing a PHP injection payload in the password field that had no bearing on the actual vulnerability — the injection point and bypass were already proven via the username field alone; the password content was irrelevant once the `OR '1'='1'` short-circuited the `WHERE` clause.
- Took "in plain sight" too literally as "visible on the rendered page" at first and tried curl-ing for it, when the hint specifically meant the raw HTML source (view-source), which is a different view than both the rendered page and a plain curl response in this case.

## Tools used
- Browser (manual form submission, view-source)

## Lesson learned
- A page that echoes back the literal constructed SQL query is a huge gift for understanding exactly how your input lands in the `WHERE` clause — use that feedback to confirm the injection is working before assuming failure.
- "In plain sight" style hints in web challenges often mean the browser's **rendered view** and the **raw HTML source** are two different things — always check view-source separately from what's visually displayed, since content can be present in markup but hidden from view (via CSS, positioning, or simply not inside a visibly-styled element).

## Flag
`academy{L00k5_l1k3_y0u_solv3d_it_b57ed0cd}`