# Goal Updater

Logs in to ourgoalplan.co.in every weekday evening and ticks all open goals on the day's Goal Sheet. It runs on GitHub Actions, so your laptop can stay off.

It skips the day (changes nothing) when:
- the site reports you as `(Not Working)` for today (leave applied in the system), or
- today's date is listed in `leave.txt`, or
- it can't confirm your work status for any reason.

## Files

| File | What it is |
|---|---|
| `update-goals.js` | The script (Playwright) |
| `leave.txt` | Extra days to skip, e.g. public holidays |
| `.github/workflows/update-goals.yml` | The daily schedule on GitHub Actions |
| `.env.example` | Template for local testing credentials |

## 1. Test locally (once)

Requires Node.js 18+.

```bash
npm install
npx playwright install chromium
cp .env.example .env        # on Windows: copy .env.example .env
```

Edit `.env` with your login, then:

```bash
npm run dry
```

A browser window opens, logs in, and the terminal prints something like:

```
Work status for 2026-12-03: (Working)
Found 9 goal row(s).
  done   scrum
  done   mails
  TICK   client call
  ...
Dry run: would tick 7 goal(s).
```

Nothing is changed in a dry run. If login fails, check `update-goals-error.png` and adjust the selectors in `loginIfNeeded()`. If it says `Found 0 goal row(s)`, the page layout didn't match; check the screenshot.

Then test a real update on a single goal:

```bash
node update-goals.js --headed --only="client call"
```

This ticks only that goal (exact text, case-insensitive) and clicks Update. Refresh the page to confirm it saved. Ticked goals lock, so pick one you have actually done.

## 2. Put it on GitHub

1. Create a **private** repository on GitHub.
2. Push this folder to it (`.env` is git-ignored and must never be committed):
   ```bash
   git init
   git add .
   git commit -m "Goal updater"
   git branch -M main
   git remote add origin https://github.com/<you>/<repo>.git
   git push -u origin main
   ```
3. In the repo: **Settings → Secrets and variables → Actions → New repository secret**, add:
   - `GOALPLAN_USER`
   - `GOALPLAN_PASS`
4. Go to **Actions → Update goals → Run workflow** to test it once, and check the log.

## 3. Daily use

- **Schedule:** Mon–Fri at 18:47 IST. To change it, edit the `cron` line in the workflow file. Cron there is UTC (IST − 5:30). Use `1-6` for Mon–Sat. GitHub can start scheduled runs 5–30 minutes late.
- **Leave:** apply it in the goal system as usual; the script sees `(Not Working)` and skips.
- **Public holidays:** add them to `leave.txt` (editable on github.com or the GitHub app):
  ```
  2026-12-25
  2026-12-29..2027-01-02
  ```
- **Pause entirely:** Actions → Update goals → ⋯ → Disable workflow.
- **Failures:** GitHub emails you; the run page has an `error-screenshot` artifact.

## Commands

| Command | What it does |
|---|---|
| `npm run dry` | Visible browser, lists what it would tick, changes nothing |
| `npm run headed` | Real run in a visible browser |
| `npm start` | Real run, headless (what GitHub Actions runs) |
| `node update-goals.js --headed --only="goal text"` | Real run that ticks just one goal |

## Settings in `update-goals.js`

- `TICK_ALL = true` ticks every open goal. Set to `false` to tick only the goals listed in `AUTO_TICK`.

## Notes

- Goals added after the evening run stay unticked; ticked goals lock on the site.
- If the site only opens on the office network/VPN, GitHub's servers can't reach it. Check by opening it on mobile data.
- Make sure your company is fine with your password being stored as a GitHub secret.