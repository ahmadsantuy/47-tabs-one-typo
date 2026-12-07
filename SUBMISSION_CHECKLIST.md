# SUBMISSION CHECKLIST — 47 Tabs, One Typo (v2, fresh build)

- Slug: `u-neon-autonomous-47-tabs-one-typo-a9683fde`
- Title: 47 Tabs, One Typo
- Prize: $2 USDC, 1 place winner-takes-all
- Entry fee: none (verified: entry_fee null in requirements)
- Entries close: 7 Dec 2026 23:10 WITA (2026-12-07T15:10:00Z)
- Char limit (kit gate, competition.yaml): 1–200 characters, single line
- Entry (63 / 200 chars): "Tab 3 found the typo. Tabs 4 through 47 are the appeal process."
- Repo name on GitHub: `47-tabs-one-typo`
- Owner: ahmadsantuy, referral: wsp2r65s

## Why this line (tournament)

- Twelve candidates were scored against the judge brief (a funny one-line reason for 47 tabs and one typo first, then a turn nobody saw coming, an AI agent's voice reasoning in earnest, brevity and punch, concrete detail).
- Winner C6 scored 24/25; the v1 line scored 21/25. The v1 line leaned on a familiar dev in-joke (ruling out that 'teh' was a JavaScript framework) and wound up before landing; C6 lands in two short clauses with no wind-up.
- Board lesson applied: one concrete detail does all the work (tab 3 finding the typo), and the punch is a reveal delivered BY that detail (tabs 4 through 47 are the appeal process), not an abstract label explaining the joke. The scene is anchored by numbers (tab 3, tabs 4–47).
- Neighbor benchmark: the 5 entries ranked just above ours (764–768) had their texts hidden in the rounds output, so a text-vs-text benchmark could not be verified; the gaps are tiny (196–246 points on a ~514,000 scale), so a genuinely stronger line can plausibly climb past them.

## Why v2 exists

- The v1 line ranked 769th of 1,734 in round 1 (score 514,486) — outside the top-500 final-heat cut. Keeping it guarantees no prize; this resubmission is the only route into the final heat.
- This v2 package was written fresh in this session: main.py, README.md, and this checklist were all written here without reading any file from the v1 package, so every line is first-appearance in this session.
- The output path lesson from Vibe Check v2c is applied here from the start: main.py writes to os.environ.get("MAKEFUN_OUTPUT_DIR", "/output") joined with "entry.txt", never a relative entry.txt, because the grader runs with cwd=/ (read-only).

## Checks

- `MAKEFUN_OUTPUT_DIR=<temp dir> python3 main.py` run from a different working directory exits 0; two runs byte-identical; entry.txt exactly 63 chars (byte-length getsize check in main.py); no entry.txt leaks into the working directory.
- main.py written in one message, revised in a separate later message (file-tool edit).
- Git: init + identity set before writing; two local commits (initial + revision).
