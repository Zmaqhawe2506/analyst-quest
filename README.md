# Analyst Quest

A gamified study app for **Python, SQL and SOC analyst** skills, built for my own 8-week SQL Data Analyst roadmap and hosted on my business site.

**Live:** https://kryptodesignz.co.za/quest/ (installable on Android as an app)

## What it does
- **12 levels in 3 tracks** (Python, SQL & data, Cyber / SOC). Pass a checkpoint with 4 out of 5 to unlock the next level.
- **Review pile:** every missed question comes back until it's answered correctly (spaced repetition).
- **8 real coding labs.** Python and SQL run in the browser through Pyodide (Python compiled to WebAssembly) and SQLite, and are auto-graded.
- **Roadmap lock:** SQL levels open only as I pass each level of my study roadmap, and the Cyber track stays locked until February, so I can't skip ahead.
- **Scoreboard:** XP, ranks, streaks, accuracy, best score and stars per level, recent runs.
- **Installable and works offline:** web app manifest plus a service worker.

## Tech
Plain HTML, CSS and JavaScript in one file, with no framework or build step · Pyodide + SQLite for the labs · localStorage for progress · PWA (manifest + service worker) · hosted on shared hosting (DirectAdmin).

## How it was built (AI-assisted)
I built this together with **Claude (Anthropic's AI assistant)**. Claude wrote most of the code.

My part:
- **Product owner:** decided what the app had to do (gated levels, review pile, roadmap lock, scoreboard, Krypto Designz branding) and gave feedback on each version until it looked and worked the way I wanted.
- **Content direction:** the questions follow my own study plan and use realistic practice data (a cleaning-products sales table and an SSH login log).
- **Testing and deployment:** played through it, reported problems, and deployed it to my own hosting as an installable app.

What I'm learning from it: how the SQL lab grader compares my query's result with the expected result, how the service worker caches files for offline use, and how the state is saved in localStorage.

## Run it locally
```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Notes
- All practice data is made up.
- Progress is saved only in the browser on that device.

---
Part of my learning journey towards data analyst and SOC analyst roles. See also [soc-journey](https://github.com/Zmaqhawe2506/soc-journey).
