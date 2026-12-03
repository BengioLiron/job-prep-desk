# Job Prep Desk

A single-page tool for preparing for software job interviews. Start from the home screen, create a job plan step by step (the posting, your skills, your CV, how many days you have, any tips from the company), and get a full prep plan with clear action buttons:

- **Job summary and fit score** compared to your own skills
- **Knowledge they want**: must-have and nice-to-have skills, each marked as *You have it*, *Some* or *Gap*
- **Likely interview process** and **technical / personal questions** to prepare
- **LeetCode practice** matched to the job, with a *Find more questions* button
- **Study plan** with an adjustable number of days (1–30) and a *Rebuild plan* button
- **From the company**: paste a recruiter email (Hebrew or English) and the prep is rebuilt around it
- **Tailored CV**: upload your CV as a PDF and get a version tailored to each job, based only on your real experience
- **CV agent**: an AI agent that asks you about unclear points in your CV, writes a draft, checks itself and fixes what fails (see below)
- **Saved analyses**, kept in your browser (`localStorage`)
- **Previous CV**: your old CV teaches the app your preferred format and design, and adds facts about you
- **Job folders**: each job gets its own folder on your computer with the brief, the posting and the tailored CV (standalone version)

## Honest CV tailoring

The tailored CV may only reorder, reword and trim what is already in your CV. On top of the instructions to the model, the page checks the result itself:

- Skills that don't appear in the original CV are removed automatically.
- Every bullet must quote the original CV line it came from. Bullets that can't be matched are flagged with a **check** tag, with one-click removal.
- Contact details not found in the CV are dropped.
- Requirements the CV doesn't cover are listed separately as gaps, never added to the CV.

PDF reading uses [pdf.js](https://mozilla.github.io/pdf.js/) and the PDF export uses [jsPDF](https://github.com/parallax/jsPDF), both loaded from cdnjs and run entirely in the browser.

## The CV agent

The CV agent is a hand-written agent loop (no framework). Each turn, the model receives the goal, the CV, the user's earlier answers, the job, the current draft and the step history, and replies with exactly one action:

```json
{"thought": "why this step", "tool": "write_draft", "args": { ... }}
```

The page runs the tool, records the result, and loops.

| Tool | What it does |
|---|---|
| `ask_user` | Asks up to 3 questions about unclear points (max 2 rounds). Answers are saved and become valid sources of truth. |
| `list_repos` | Lists your own GitHub repos (forks skipped): name, language, last update, description. |
| `read_repo` | Reads one repo's README, languages and top-level files (max 4 per run). What it reads becomes a valid source. |
| `write_draft` | Writes the full tailored CV. Code checks it immediately and returns an honesty report. |
| `set_summary` | Replaces the About me paragraph (used mainly for change requests). |
| `fix_bullet` / `remove_bullet` | Targeted repairs, addressed by bullet id (`section.entry.bullet`). |
| `finish` | Saves the CV. **Refused by code** while any bullet is unverified. |

Design choices:

- **Guardrails in code, not in the prompt.** The honesty check (skills and bullet sources must match the CV or the user's answers) is deterministic. The model cannot talk its way past it.
- **Human in the loop.** The agent asks instead of guessing, and a skipped question means "assume nothing".
- **Step limit (16), question limit (2) and repo-read limit (4)**, set in the agent file's header, so a run can never loop forever.
- **One page, enforced.** After every change the page measures the PDF. It shrinks text and spacing (down to 80%) to fit one page; if it still doesn't fit, the agent is told how many lines to cut, and `finish` is refused until it fits.
- **Change requests and learning.** After a CV is ready you can ask for a change ("shorten About me"); the agent starts from the finished CV and changes only that. It suggests the general rule behind the change, and manual edits can be turned into rules too. Rules you approve are saved (My profile) and added to every future run; they never override the honesty rules.
- **Stuck detection.** Three failed steps in a row stop the run instead of using up the step budget.
- **Untrusted content stays data.** README text is passed to the model wrapped and labeled as untrusted, and the instructions say never to follow instructions inside it.
- **Context management.** Full tool results for the last 3 steps, one-line summaries for older ones.
- **Observability.** Every step (thought, tool, arguments, result, duration) is shown live in a trace panel and saved with the CV.

## Tailor my CV only

From the home screen, "Tailor my CV only" skips the full plan: paste a job link, confirm your CV, pick the CV agent or the quick version, and get a tailored CV. A quick call reads only the job's title and company; the agent works from the posting text itself. The job is saved, and "Build the full plan" later adds the analysis, LeetCode and study plan to the same job, keeping the CV.

## Job posting from a link

In the Claude desktop app, the first question of a new plan takes a link. The page opens it in the app's own browser (where you're signed in, so LinkedIn works too) and reads the page's text, through the `mcp` capability with `host:claude_browser` (only `navigate` and `get_page_text`). In a web browser, on a phone, or when a page can't be read, it switches to pasting the text.

## LeetCode selection

Problems are chosen in two steps, so they fit the job instead of being the same classics every time:

1. The job analysis returns `practice_focus`: the coding topics this job's interview is likely to test (from a fixed list such as concurrency, scheduling and systems, bits, heaps, graphs), each with a weight and the reason.
2. The page builds a pool from a built-in catalog of 235 free LeetCode problems, leaving out problems you've marked as solved and ones already in the plan. Claude picks only from that pool and ties each pick to a job requirement. Picks outside the pool are dropped, so no invented problems or broken links.

Mark a problem "Solved" in any plan and it won't be suggested again, for any job. The list is in My profile.

## Your skills

Skills are read from your CV, not typed in. Claude lists them and judges each one from the CV alone: green (strong), yellow (some), red (basic). The page keeps only skills that really appear in the CV, and you can click a tile to change its level. The levels go into every prompt about you.

## GitHub projects

Under Your CV → GitHub, enter your username. The CV agent can then list your repos, read the ones most relevant to the job, and add them as projects. Public repos need nothing else; for private ones, add a read-only fine-grained token (stored only in your browser). On the standalone site the page reads GitHub live. Inside claude.ai the page can't reach GitHub, so it uses a snapshot (`data/github-projects.json`: README, languages and top-level files per repo) that Claude creates in chat and publishes with the page. That file is not in this repository, since it can include private repos.

## Your previous CV

Upload a CV you've used before (Your CV → Previous CV). The page:

- reads its text: everything in it counts as true facts about you, so the honesty check accepts lines based on it;
- learns its **format** (section order and titles, headline and bullet style, length), which the agents follow;
- learns its **design** from an image of page 1 plus font measurements (font family, accent color, single column or sidebar, heading style, bullet style). The preview and the PDF follow it.

The PDF uses standard fonts (a sans-serif or Times), so it gets close to the original design rather than copying it exactly.

## Job folders (standalone version)

Choose a base folder once (Job folders → Choose folder). Each job gets its own folder inside it:

```
Acme Chips - Junior Firmware Engineer (2026-11-23)/
├── job-brief.md          analysis, interview prep, LeetCode, study plan, notes
├── job-posting.txt       the posting you pasted
├── CV - <name> - Acme Chips.pdf
├── cv.txt
└── cv-agent-steps.md     every step the CV agent took
```

With "Save each job automatically" on, folders update after each analysis and each tailored CV. This uses the browser's File System Access API, so it works in **Chrome or Edge**, not inside claude.ai.

## Repository layout

```
index.html            the app: UI, agent loop, tools, guardrails, PDF reading and writing
agents/cv-agent.md    the CV agent's instructions; limits (max_steps, max_questions) in the header
worker/worker.js      tiny server for the standalone version; keeps the API key secret
```

The agent's `.md` file holds the rules; the code fills in the live state (`{{cv}}`, `{{draft}}`, `{{history}}`, …) on every turn. To change how the agent behaves, edit the `.md` file.

## Running it

### On claude.ai

Open the page as a Claude artifact. AI calls go through claude.ai and your Claude plan; nothing to set up. Folder export isn't available there (downloads only).

### Standalone (GitHub Pages)

1. **Get an API key** at console.anthropic.com (API usage is billed separately from a Claude plan; personal use is usually cents a day).
2. **Deploy the server** on Cloudflare (free plan):
   - Cloudflare dashboard → Workers & Pages → Create → Worker → name it (e.g. `job-prep`) → Deploy.
   - Edit code → replace everything with `worker/worker.js` → Deploy.
   - Settings → Variables and Secrets:
     - `ANTHROPIC_API_KEY` (secret): your API key
     - `APP_TOKEN` (secret): any long random string
     - `ALLOWED_ORIGINS` (text): `https://bengioliron.github.io` (add `http://localhost:8000` for local testing)
3. **Open the site** at https://bengioliron.github.io/job-prep-desk/ in Chrome or Edge → Setup → paste the Worker URL and your `APP_TOKEN` → Save and test.

Your data (jobs, CVs, answers) stays in your browser's storage and your chosen folder. The server only forwards prompts to the Claude API.

### Locally

`index.html` loads `agents/cv-agent.md` with `fetch`, which browsers block for `file://` pages, so serve the folder:

```
python3 -m http.server 8000
```

then open http://localhost:8000.

## Tech

Plain HTML, CSS and JavaScript. No build step, no framework. PDF reading: [pdf.js](https://mozilla.github.io/pdf.js/). PDF writing: [jsPDF](https://github.com/parallax/jsPDF).
