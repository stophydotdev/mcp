---
name: watch-for-changes
description: Creates, lists and deletes Stophy monitors that check a page, a search or a site tool on a schedule and call a webhook when it changes. Use for "tell me when the price drops", "alert me about new listings", "watch this page" or "check this every hour".
---

# Watch for changes

A monitor sends a webhook. It can't send an email or a chat message. If the user hasn't given an HTTPS address that receives webhooks, still do steps 1 and 2. Then report the current value, ask for the address, and stop.

## Create one

1. List the monitors. If one already watches this, tell the user and stop.
2. Run the call once and check that it returns the thing to watch. For a well-known site, find its site tool first with the `site-data` skill. For anything else, use `scrape` or `search`.
3. Choose what counts as a change.

   | The user wants | `run` | `alert` |
   | --- | --- | --- |
   | A price below a number | A site tool, or `url` with the `json` format | `{"field": "price.amount", "below": 40}` |
   | New posts, jobs or listings | A site tool or a `query` | `{"new": true}` |
   | Any change to a page | `url` | Leave it out |

   Take the `field` path from the result of step 2.
4. Choose `every`: `15m`, `1h`, `6h`, `1d` or `7d`. Take the slowest that still helps.
5. Tell the user what you will watch, how often, and where alerts go. Every check costs the same as the call it runs, until the monitor is deleted. Wait for a yes.
6. Create it. Report its id and its `monthly_cost_usd`.

## Know what it does

- The first check only saves a starting point, so it never alerts.
- A price that stays below the number alerts once.
- After 10 failed checks in a row, the monitor stops.

Delete a monitor only when the user asks for that one.
