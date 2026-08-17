# Job Hunter Skill

## Overview
Resume-driven job search engine. Accepts a resume file, parses skills/experience/location, asks user for preferences upfront, searches job boards for listings, deep-matches resume skills/experience to job descriptions, filters by remote preference and salary range, and outputs results in a markdown table.

## Browser Automation (Recommended, Not Required)

Full coverage — including LinkedIn, Indeed, and Glassdoor, which block or JS-gate non-browser requests — needs the **Claude in Chrome** browser extension connected.

1. **Check connection first:** call `tabs_context_mcp` (load Claude in Chrome tools via ToolSearch if deferred). If it reports the extension isn't connected, don't block the whole skill on it — proceed to the Fetch-Only Fallback below and tell the user browser-gated boards were skipped.
2. **If connected:** use `navigate` / `get_page_text` / `find` / `computer` to open each board's search URL, extract listings, and paginate. Close tabs when done with a board.
3. If the user wants full coverage and the extension isn't connected, tell them: install it at https://chromewebstore.google.com/detail/fcoeoabgfenejglbffodgkkbkcdhcgfn, sign in with the same account, then re-run the search.

### Fetch-Only Fallback (Works Without a Browser)
Several boards return real, parseable listings (title, company, salary, link) via a direct fetch — no browser needed: **Built In**, **ZipRecruiter**, **SimplyHired**, **Wellfound**, **We Work Remotely**, **RemoteRocketship**. Use these as the primary source when the browser isn't available; note in the final output which boards were included vs. skipped so the user knows the coverage tradeoff. Do not silently claim full coverage — always state which mode was used.

## Workflow

### Step 1: Ingest & Parse Resume
1. Read the resume file (accept `.pdf`, `.docx`, `.txt`, `.md`)
2. Extract:
   - **Name & Contact Info**
   - **Location** (city/state/zip — used for location-based search)
   - **Current/Most Recent Job Title**
   - **Years of Experience**
   - **Core Skills** (technologies, tools, methodologies, certifications)
   - **Industry/Domain Experience**
   - **Education Level**
   - **Seniority Level** (entry, mid, senior, lead, staff, principal, executive)
3. Summarize parsed resume into a structured profile for matching

### Step 2: Detect Qualified Roles
Based on the parsed resume, generate **5-15 candidate job titles** the person would be qualified for. Consider:
- Direct matches to current/past titles
- Adjacent roles (skill overlap)
- Step-up roles (promotion track)
- Lateral roles (industry pivot potential)
- Variations and synonyms (e.g., "Software Engineer" ↔ "Software Developer" ↔ "SWE")

### Step 3: Present Profile & Get User Preferences (BEFORE Searching)
Present the parsed profile and detected roles, then ask the user for ALL preferences in one prompt:

**Show:**
- Parsed resume summary (name, location, current title, years, skills, seniority)
- Detected qualified roles list

**Ask for:**
1. **Work Arrangement** — choose one:
   - Remote only
   - Remote + In-person (hybrid/onsite included)
2. **Salary Range** — minimum and maximum expectation (annual USD)
3. **Confirm/edit detected job titles** — add/remove from the list
4. **Confirm/edit location** — detected from resume, for in-person searches

**Do NOT proceed to search until user confirms.** This avoids wasting searches on wrong parameters.

### Step 4: Search Job Boards

1. Check whether Claude in Chrome is connected (see Browser Automation section above). Decide mode: full (browser) or fetch-only (fallback).
2. For each board in scope, per title:
   - **Fetch-only mode:** fetch the board's search URL directly and parse listings from the returned content.
   - **Browser mode:** open a tab, navigate to the search URL, extract listings via `get_page_text`/`find`, paginate, close the tab when done with that board.
3. Extract per listing: job title, company name, location, salary (if visible), job listing URL.
4. Don't run more than 3-4 boards per title unless the user asks for deeper coverage — prioritize boards most likely to carry relevant senior/technical roles over exhaustive breadth.

#### Board List

**Fetch-friendly (use in fallback mode):**

| Board | Search URL Pattern |
|-------|-------------------|
| Built In | `https://builtin.com/jobs/remote/<category>/search/<title>` |
| ZipRecruiter | `https://www.ziprecruiter.com/Jobs/Remote-<title>` |
| SimplyHired | `https://www.simplyhired.com/search?q=<title>&l=Remote` |
| Wellfound | `https://wellfound.com/role/r/<role-slug>?remote=yes` |
| We Work Remotely | `https://weworkremotely.com/remote-jobs/search?term=<title>` |
| RemoteRocketship | `https://www.remoterocketship.com/us/jobs/<title>/` |

**Browser-required (JS-rendered or bot-blocked — needs Claude in Chrome):**

| Board | Search URL Pattern |
|-------|-------------------|
| LinkedIn Jobs | `https://www.linkedin.com/jobs/search/?keywords=<title>&f_WT=2` |
| Indeed | `https://www.indeed.com/jobs?q=<title>&l=Remote` |
| Glassdoor | `https://www.glassdoor.com/Job/remote-<title>-jobs-SRCH_IL.0,6_IS11047.htm` |
| Dice | `https://www.dice.com/jobs?q=<title>&location=Remote` |
| The Muse | `https://www.themuse.com/jobs?category=<category>&location=Remote` |
| FlexJobs | `https://www.flexjobs.com/search?search=<title>&location=Remote` |

Trim further based on relevance to the detected role (e.g., skip Dice/general IT boards for a pure product-management search).

#### Pacing (Browser Mode)
- Wait 2-3 seconds between page loads
- Don't open more than 3-4 board tabs simultaneously
- Process one board fully before moving to the next if memory is constrained

### Step 5: Collect & Deduplicate Listings
1. Collect all listings from fetches/snapshots across all boards in scope
2. Filter to actual job listing pages (drop homepage links, category pages, etc.)
3. Deduplicate by URL and by title+company combination
4. Collect up to **50-100 raw listings** across all boards

### Step 6: Deep Match (Resume ↔ Job Description)
For each promising listing:

1. **Get the full job description** — already present from the search fetch/snapshot in most cases; open the individual listing page if more detail is needed
2. **Parse the JD** to extract:
   - Required skills
   - Preferred skills
   - Years of experience required
   - Education requirements
   - Seniority level
   - Salary range (if listed)
   - Key responsibilities
3. **Compare to resume profile** and score on:
   - **Skill Match** (required skills present in resume) — weighted heaviest (50%)
   - **Experience Match** (years >= required) — 20%
   - **Seniority Match** (level alignment) — 15%
   - **Domain Match** (relevant experience) — 10%
   - **Education Match** (meets minimum) — 5%
4. **Calculate Match Score** (0-100)
5. **Filter by salary** — flag listings below user's stated minimum (when salary data available) rather than dropping silently, since ranges are often negotiable
6. **Filter by match score** — only include listings scoring 60+

#### Match Scoring Details

**Skill Match (50 pts):**
- Exact match to resume skill: full weight
- Partial match (e.g., JD wants PostgreSQL, resume has "relational databases"): half weight
- No match: 0
- Score = (matched_points / total_possible_points) × 50

**Experience Match (20 pts):**
- Years >= required: 20
- Within 1 year: 15
- Within 2 years: 10
- Within 3 years: 5
- >3 years short: 0

**Seniority Match (15 pts):**
- Exact level: 15
- One level above (overqualified): 12
- One level below (stretch): 10
- Two+ levels mismatch: 0

**Domain/Industry Match (10 pts):**
- Exact industry: 10
- Related industry: 5
- No match: 0

**Education Match (5 pts):**
- Exceeds requirement: 5
- Meets requirement: 5
- Below requirement: 2
- Not specified in JD: 5

**Score Tiers:**
- 80-100: Strong match — highly recommend
- 70-79: Good match — recommend
- 60-69: Moderate match — worth considering
- Below 60: Filtered out

### Step 7: Output Results

State at the top of the output which mode was used (full browser coverage vs. fetch-only fallback, and which boards were included/skipped) so the user knows the coverage tradeoff.

Present results in a **markdown table**:

| Rank | Match % | Job Title | Company | Company Info | Location | Remote? | Salary | Board | Link |
|------|---------|-----------|---------|--------------|----------|---------|--------|-------|------|
| 1 | 92% | Senior Backend Engineer | [Acme Corp](https://acme.com) | Cloud infrastructure platform | San Francisco, CA | Hybrid | $160K-$190K | LinkedIn | [Link](url) |
| 2 | 88% | Platform Engineer | [TechCo](https://techco.com) | Developer tools startup | Remote (US) | Remote | $140K-$170K | Otta | [Link](url) |

#### Company Info Collection
For each company in the results table:
1. Use what's already known from the JD/listing page, or a quick search if unfamiliar
2. Write a 1-sentence description of what the company does
3. Include as a clickable hyperlink in the Company Info column

### Step 8: Summary & Recommendations
After the table, provide:
- **Total listings found:** N
- **Listings matching your profile:** M
- **Top 5 recommendations** with brief reasoning for each
- **Skills gap analysis** — common required skills you're missing (if any)
- **Salary insights** — median/avg for matched roles vs your expectation

## Error Handling
- **Browser not connected** — don't stop the skill; switch to fetch-only fallback and disclose the coverage tradeoff in the output
- **Login required (LinkedIn)** — note the limitation in results if browser mode is unavailable
- **Rate limiting** — add delays between page loads; process boards sequentially
- **Resume parse failure** — ask user to paste resume text directly
- **Job description fetch failure** — skip listing, note in results
- **No results found** — broaden title/location/salary and retry once
- **Captcha in browser** — rare with real browser; if it happens, report and ask user to solve it

## Configuration
All configurable via user input at runtime — no hardcoded assumptions about role, location, or salary.

## Notes
- Browser automation gives fuller coverage but is not required — fetch-only fallback still returns real, usable listings from several major boards
- Salary data is often missing from listings; mark as "Not listed" when unavailable
- Match scores are heuristic, not perfect — always present results for user judgment
- **Preferences are collected BEFORE searching** to avoid wasted queries on wrong parameters
- Clean up browser tabs after search to keep the session tidy
