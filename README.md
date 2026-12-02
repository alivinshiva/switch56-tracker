# SWITCH 56 — tracker

A single-file study tracker for the 56-day switch plan. No build step, no server, no dependencies.

**Open it:** double-click `index.html` (or `open index.html`). Works offline, on desktop and mobile.

If progress doesn't stick in Safari (it blocks `localStorage` on `file://`), serve the folder instead:

```bash
cd tracker && python3 -m http.server 8000
# then open http://localhost:8000
```

Chrome, Brave, Edge and Firefox persist fine straight from the file.

## What it does

- **Today's lineup** — a Netflix-style carousel of the day's tasks: DSA video, 1–2 LeetCode problems, a Java or Spring video, a build task, a career task, and one SQL/LLD drill.
- **Catch up** — anything unfinished from an earlier day rolls into today's carousel automatically, tagged `↩ day N`. Nothing is lost.
- **Up next** — a preview of the next two days. Don't start these early.
- **The 56-day map** — every day with a completion bar. Click a day to inspect it.
- **Progress by subject** — a line chart of cumulative hours for all seven subjects: solid line = done, dashed line = plan. **Through today** zooms to the elapsed weeks; **All 56 days** shows the whole horizon. Hover a day for its numbers, click a legend chip to hide a subject.
- **Progress ring** — today's completion. Streak counts consecutive fully-cleared days.
- **Quote of the day** — 33 switch-specific lines; "another →" cycles them.
- **Light / dark theme** — the ☀/☾ button in the header. Your choice is remembered.
- **Card thumbnails** — real YouTube stills for videos, icon art for problems and drills.
- **Learning notes** — every **Done** asks for a note first: what you learned from a video, or how you approached a problem and where you got stuck. Notes show on the card and in a **Notes** tab, ordered by day, searchable across all 56 days.
- **Notes tab** — long-form lesson notes in a reader view: a day index on the left, the formatted note on the right. Pasted lesson notes (like the Java Day 4 Spring note) live here alongside your per-task notes.
- **Briefs and resources** — Build and LLD cards carry a one-line summary, a **Brief** button with the full goal, numbered steps and a "done when" check, plus curated links. Days 1–3 for now.

## Locking

Subjects unlock one day at a time. A subject's tasks for Day N stay **locked** until every earlier day of that same subject is cleared — DSA Day 3 waits for DSA Day 1 and 2, but Spring Day 3 is unaffected. Locked cards are dimmed with a lock overlay and a chip telling you which day to finish first; the 56-day map dims fully-locked days. Same-day tasks never block each other, so you can do a day's work in any order.

The point: no cherry-picking the easy video and skipping the problems. You can still inspect any day — you just can't tick a locked task.

## Learning notes

Ticking **Done** opens a note box before the task is marked complete. The prompt adapts to the lesson:

- **Video** — what you learned, what you'd struggle to explain, where you'd use it.
- **LeetCode problem** — the approach, where you got stuck, the fix you'd reuse.
- **Build / career / SQL / LLD / mock** — a matching prompt for each.

Buttons: **Save & mark done**, **Mark done without note**, or **Delete note** when one exists. `Ctrl`/`Cmd` + `Enter` saves.

- A saved note appears on the card as a small preview. Click it (or the **Note** button) to re-read or edit.
- **Undo** keeps the note, so you can revisit a lesson without losing what you wrote. **Delete note** removes only the text.
- Notes travel with **Export / Import** and survive reloads.

### Notes tab

The **Notes** tab (next to **Plan** in the header, or ✎) is the reading surface for all of them:

- **Index on the left** — every note grouped by day, in day order, with the lesson title and a two-line excerpt.
- **Reader on the right** — the full note with headings, bullets, inline code, bold key terms and `→` flows rendered from a small Markdown subset (`##`, `-`, `1.`, `**bold**`, `*italic*`, `` `code` ``).
- **Search** filters by lesson title, subject or note text; the index and reader stay in sync.
- **Edit note** jumps straight to the note box; **Open lesson** goes to the video or problem.
- **Long-form lesson notes** live here too. The Java Day 4 *Spring* note is seeded into the day-4 Spring lesson on first load, so it reads like any other note and can be edited or deleted.

A note on a still-locked lesson can be read and edited (the seeded note is visible from Day 1), but it cannot be marked done until the earlier days of that subject are cleared.

## Briefs and resources

Build and LLD tasks have no video or problem link, so Days 1–3 now carry a written brief instead of a bare title:

- **On the card** — a one-line summary and any resource links, so you can see what the task actually involves before opening it.
- **Brief dialog** — the goal, numbered steps, a "done when" check, and the resources. The **Mark done** button goes through the normal note prompt.
- **Reading ahead is allowed** — a locked card still opens its brief; it just cannot be completed.
- **Resources** are curated per task: Spring Initializr and Docker docs for the scaffold, Spring MVC and validation docs for the endpoints, SOLID/refactoring material for the LLD drills, and a low-level-design repo for further reading.

Scope note: only Days 1–3 have briefs so far. The mechanism is a `TASK_EXTRAS` map keyed by task ID, so the rest of the plan can be filled in later without touching the renderer.

## Day boundary

Days roll over at **00:00 Pacific (America/Los_Angeles)** — 13:30 IST — the same rule LeetCode uses. The countdown in the header shows time to reset. If you are in India, your "today" is the PT day, so the date can look one day behind your local calendar after 13:30 IST. That is intentional.

## Progress storage

Everything lives in `localStorage` under `switch56.v2`:

```json
{
  "v": 2,
  "start": "2026-11-25",
  "done": { "d1-dsa-41": true },
  "notes": {
    "d1-dsa-41": { "t": "Hashmap stores value → index; one pass, check before insert.", "at": "2026-11-25" }
  },
  "qoff": 0,
  "theme": "dark",
  "chart": "day",
  "seeded": { "d4-spring-1": 1 }
}
```

- It is per-browser and per-device. Clearing site data erases it.
- **Export** writes `switch56-YYYY-MM-DD.json`. **Import** restores it on another machine.
- **Start date** (Settings) sets which PT date is Day 1. Changing it re-maps every task; completed task IDs stay valid.
- `notes` is keyed by task ID; each entry is `{ "t": "text", "at": "YYYY-MM-DD" }`. Notes are optional, so old exports without this key still import.
- `seeded` is a per-note map of bundled lesson notes already applied (currently the Day 4 Spring note). Deleting one keeps it deleted; adding a new bundled note in a later version still reaches an existing browser.
- `theme` and `chart` only remember your display preferences; deleting them is harmless.

## What's inside

| Week | Theme | Focus |
|---|---|---|
| 1 | Foundations | Hashmaps, Java internals, first Spring endpoint |
| 2 | Momentum | Sliding window, binary search, stacks, Spring container |
| 3 | Depth | Linked lists, trees, professional REST API |
| 4 | Persistence | LCA, BST, heaps, Hibernate, N+1, Flyway |
| 5 | Graphs | BFS/DFS, topo sort, Dijkstra, transactions |
| 6 | Security + DP | Recursion, backtracking, 1D DP, JWT |
| 7 | Production | 2D DP, greedy, bits, Docker, CI, deploy |
| 8 | Close | Revision, mocks, offers |

**356 tasks · 63 LeetCode problems · 104 curated episodes** (~95 from the four playlists, cherry-picked in `../12-final-study-stack.md`).

Video runtimes are shown at **1.5×**, per the plan's 70/30 rule: 30% video, 70% coding. If you fall behind, cut videos — not problems.

## Editing the plan

The whole plan is data, inside the single `<script>` at the bottom of `index.html`:

- `WEEKS` — 8 weeks × 7 days: `dsa`, `java`, `spring`, `build`, `career`, `sql`, `lld`, `pn` (problem count).
- `PROBLEMS` — `[name, slug, difficulty, pattern]`; links are built from the slug.
- `DSA_EP` / `JAVA_EP` / `SPRING_EP` / `AMIG_EP` — `episode: [title, seconds, videoId]`.
- `QUOTES` — `[text, author]`.
- `TASK_EXTRAS` — optional `summary`, `brief`, `steps`, `done`, and `links` for tasks without a video/problem URL.
- `buildPlan()` — spreads each week's items across Mon–Sat; Sunday is review + mock.

Change a title, swap a problem, add a quote. Task IDs are derived from day + episode number, so re-ordering within a day keeps completed state.
