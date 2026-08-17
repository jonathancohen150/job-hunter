# Job Hunter

A Claude Code skill that parses a resume, asks for work-arrangement and salary preferences up front, searches multiple job boards, deep-matches every listing against the resume on a weighted rubric, and outputs a ranked, scored table — with an honest account of what it could and couldn't cover.

Originally built for personal use, then adopted as one of the broader set of available Claude skills.

## What's here

- **`SKILL.md`** — the full skill definition: resume parsing, the two coverage modes (full browser automation via Claude in Chrome, or a fetch-only fallback that still returns real listings from six boards without a browser), the weighted match-scoring formula, and the board list.
- **`examples/sample-output.md`** — a trimmed excerpt from a real run: real companies, real titles, real posted salary ranges, real match scores.

## Why it's shaped this way

Two design decisions matter more than the matching logic itself:

- **Preferences are collected before searching, not after.** Running the same searches multiple times because a parameter was wrong wastes both the user's time and the search budget.
- **Coverage is disclosed, not implied.** If a board is skipped, or a source like LinkedIn blocks further browsing mid-run, the output says so explicitly rather than presenting partial results as complete. A ranked list that quietly under-covers the market is worse than one that's honest about its gaps.

## Match scoring

Skill match (50%), experience match (20%), seniority match (15%), domain match (10%), education match (5%) — full breakdown in `SKILL.md`. Listings below a 60 composite score are filtered out rather than shown ranked-but-weak.
