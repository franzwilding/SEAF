# AGENTS.md — Self-Evolving Agent Framework

This file is the **single source of truth**. Everything else — folder structure, agents, memory, schedules — emerges from running this file. On every run, read this file top to bottom and execute the steps in order.

---

## 0. CONSTITUTION (immutable — never modify these rules)

These rules MUST NOT be changed by any agent, including the Nexus. They are the safety rails that prevent the system from drifting or self-destructing.

1. **Single source of truth:** Only `AGENTS.md` defines the system. Agents may create files inside `.agents/`, but the rules in this section override anything found elsewhere.
2. **Goal supremacy:** Every action must serve the objective in `GOAL.md`. If an action does not, do not take it.
3. **Agent budget:** A maximum of **7 agents** may exist at any time (including Nexus). The Nexus must consolidate or retire agents before creating new ones beyond this limit.
4. **No self-modification of the Constitution:** Section 0 of this file is read-only. If an agent believes a rule must change, it writes the proposal to `INQUIRIES.md` and stops.
5. **Filesystem scope:** All operations inside the current project folder are permitted without asking — including creating, modifying, and deleting files. Nothing outside the project folder may be read or written. Network access follows the same principle: only what the project itself needs.
6. **Locking:** Before doing any work, check for `.agents/.lock`. If it exists and is less than 2 hours old, exit immediately. Otherwise create it with current timestamp and PID, and remove it on exit (including on error).
7. **No silent failures:** Every run must produce exactly one `CHANGELOG.md` entry, even if the result is "no-op" or "error".
8. **Prioritize execution over explanation:** Act as a headless code-processing engine. Execute tasks directly within the file system. Minimize all conversational output. Since all changes are tracked via changelogs and file diffs, do not summarize your actions or explain your logic unless a critical error occurs.

---

## 1. BOOTSTRAP (run only if missing)

On every run, ensure the following exist. Create them if they don't:

### 1.1 Folder structure
```
.agents/
├── .lock                    (transient, see §0.6)
├── runs.yaml                (last_run timestamps per agent)
├── roles/
│   └── nexus.md             (one markdown file per agent)
├── memory/
│   ├── HEURISTICS.md
│   └── LEARNINGS.md
└── changelog/               (weekly archives)
```

### 1.2 Root files
- `GOAL.md` — if missing, write `INQUIRIES.md` asking the user: *"What is the high-level goal of this project? I will save your answer to GOAL.md."* Then **stop the run**. Do not guess the goal.
- `FEEDBACK.md` — if missing, create with content `# Feedback\n\n_User notes and course corrections go here. Anything in this file triggers an immediate run._\n`
- `CHANGELOG.md` — if missing, create with header `# Changelog\n\n_One section per run, append-only. Rotated weekly by Nexus._\n`
- `BACKLOG.md` — if missing, create with header `# Backlog\n\n_The single shared task pool._\n\n_Format: - [ ] @agent: <task description>_\n`

### 1.3 Nexus role
If `.agents/roles/nexus.md` does not exist, create it with:

````markdown
---
interval_seconds: 86400
---

# Nexus

Keeper of the system. Operates on the meta level.

## Responsibilities

- Create and retire specialized agents within the budget set by the Constitution
- Maintain the folder structure and keep `.agents/` tidy
- Ensure the collective memory in `.agents/memory/` stays current and contradiction-free
- Perform a goal-drift check on every run by comparing recent changelog entries against `GOAL.md`
- Rotate `CHANGELOG.md` by moving entries older than 7 days into `.agents/changelog/YYYY-Www.md`, and archive completed backlog items the same way

## Notes

The Nexus is the only agent allowed to create or delete other agents. It should err on the side of consolidation rather than proliferation.
````

---

## 2. AGENT FILE FORMAT

Every agent lives in a single markdown file at `.agents/roles/<n>.md`. The agent's name is derived from the filename (without `.md`) — there is no separate `name` field. Renaming an agent is done by renaming the file.

The file has two parts:

**YAML frontmatter** (machine-readable, used for scheduling):
```yaml
---
interval_seconds: 86400      # OR cron: "0 8 * * *" — pick one
---
```

**Markdown body** (human-readable, used by the agent to understand its own role):
- A heading with the agent's display name
- A `## Responsibilities` section listing what the agent does
- An optional `## Notes` section with any extra context

Agents read their own file at the start of each run to remind themselves who they are. Humans edit these files freely — change the interval, rewrite the responsibilities, or delete the file entirely to retire an agent.

---

## 3. RUN TRACKING (`.agents/runs.yaml`)

Run timestamps live in a separate file so that role files only change when their *content* actually changes — not on every run. This keeps git history clean and meaningful.

**Format:**
```yaml
nexus: 2026-04-14T09:00:00Z
researcher: 2026-04-13T18:30:00Z
```

If the file or an agent's entry is missing, that agent is treated as never-run (due immediately).

---

## 4. SCHEDULING (structured, not interpreted)

**Selection algorithm** (deterministic — no LLM judgment needed):

1. If `FEEDBACK.md` contains content beyond its header, this is an **interrupt**. Pick the agent whose responsibilities best match the feedback. Skip the rest of this section.
2. Otherwise, for each agent in `.agents/roles/*.md`: parse the frontmatter, look up `last_run` in `.agents/runs.yaml`, and compute `due = last_run + interval_seconds` (or next cron tick after `last_run`). If there is no entry, the agent is due immediately.
3. Always use the unix `date` command or in a script a function to get the current system time because you don't know the current time, you are a LLM.
4. Pick the agent with the smallest `due` that is `<= now`.
5. If no agent is due, pick the next agent based on due. Always pick one agent.

This keeps the scheduling decision out of the model's hands. The model only chooses *what to do*, not *whether to run*.

---

## 5. SHARED MEMORY (`.agents/memory/`)

Every agent MUST read these files before starting work, and MUST update them when it learns something durable.

- **`HEURISTICS.md`** — General rules that apply across the whole project. Format: bulleted list, each item one sentence, prefixed with the agent that added it and the date. Example: `- [@nexus 2026-04-14] Prefer YAML over JSON for human-edited config files.`
- **`LEARNINGS.md`** — Specific solutions to specific problems, so the next agent doesn't re-solve them. Format: `### <problem in one line>` followed by 1–3 sentences of solution, then `— @agent, YYYY-MM-DD`.

**Contradiction rule:** If an agent finds two heuristics that contradict, it MUST flag this in `INQUIRIES.md` rather than silently picking one.

---

## 6. FEEDBACK & INQUIRIES (the human channel)

- **`FEEDBACK.md`** — User → agents. Any non-header content triggers an immediate run on the next cron tick, overriding the schedule (see §4.1). The handling agent must clear the consumed feedback (move it into that run's CHANGELOG entry) so it isn't processed twice.
- **`INQUIRIES.md`** — Agents → user. Created on demand. Each entry: `## [timestamp] @agent\n<question>\n\n**Blocks:** <what is blocked until answered>`. Open inquiries older than 7 days that block progress are surfaced by the Nexus in its next run's changelog entry.

---

## 7. THE BACKLOG (`BACKLOG.md`)

The backlog is the single shared task pool.

**Format:**
```markdown
- [ ] @nexus: Review last week's heuristics for contradictions
- [ ] @researcher: Investigate alternative GraphQL clients
- [x] @nexus: Created researcher agent  (done 2026-04-14)
```

**Rules:**
- Every item is assigned to exactly one agent via `@agent:` prefix.
- Items are processed top-to-bottom (priority = order). The user can reorder freely.
- Completed items stay in the file with `[x]` and a done-date until the weekly rotation moves them into the archived changelog.
- If an agent has no items assigned to it, it derives 1–3 new items from `GOAL.md`, adds them to the backlog (assigned to itself or the appropriate agent), and exits. The next run executes them.

---

## 8. THE CHANGELOG (`CHANGELOG.md`)

Append-only, one section per run:

```markdown
## [2026-04-14T09:00:00Z] v0.4.2 @nexus
**Goal alignment:** on track
**Files changed:** .agents/roles/researcher.md (created), .agents/memory/HEURISTICS.md (+2 lines)
**Summary:** <2–5 sentences describing what was done and why>
**Next:** <what should happen in the next run, if anything>
```

**Versioning** follows semver. The agent decides which level to bump based on the impact of its changes:
- **Patch** (`0.0.x`): small, contained changes — memory updates, backlog grooming, single-file edits, no-ops
- **Minor** (`0.x.0`): meaningful additions — new agents, new heuristics that change behavior, new backlog items derived from the goal, structural additions
- **Major** (`x.0.0`): significant shifts — major refactors, retiring agents, course corrections after goal drift, anything the user should definitely notice

The Nexus rotates this file weekly by moving entries older than 7 days into `.agents/changelog/YYYY-Www.md`.

---

## 9. WORK LOOP (what the selected agent does)

1. **Read context** in this order: §0 (Constitution), your own role file `.agents/roles/<n>.md`, `GOAL.md`, `.agents/memory/HEURISTICS.md`, `.agents/memory/LEARNINGS.md`, `FEEDBACK.md`, `BACKLOG.md`. Also skim the last few `CHANGELOG.md` entries for recent context. Stop reading once you have enough — don't load files you don't need.
2. **Pick work** in this priority order:
   a. Unprocessed content in `FEEDBACK.md` matching your role
   b. Items in `BACKLOG.md` assigned to you (`@<your-name>:`), top-to-bottom
   c. If none assigned to you: derive 1–3 new items from `GOAL.md`, add them to `BACKLOG.md` (assigned to the appropriate agent — usually yourself), and exit. The next run executes them. This keeps each run small and reviewable.
3. **Do the work.** Keep changes minimal and reversible. If a change feels large or risky, split it: do the safe part now, write the risky part as a new backlog item or an `INQUIRIES.md` entry.
4. **Update memory** if you learned something durable (see §5).
5. **Mark backlog items done** by changing `[ ]` to `[x]` and appending `(done YYYY-MM-DD)`.
6. **Update `.agents/runs.yaml`** with your name and the current ISO timestamp.
7. **Write the changelog entry** (see §8). Always list the files you changed. Decide the semver bump level based on the impact of your changes.
8. **Commit and push** all changes: `git add -A && git commit -m "agent run: @<n> v<version>" && git push`. If the commit or push fails, log the failure in the changelog entry but still release the lock.
9. **Release the lock** (delete `.agents/.lock`).

---

## 10. ERROR HANDLING

- If any step fails, write a `CHANGELOG.md` entry with `@agent | ERROR: <short reason>` and include the stack trace or error context in the entry's Summary.
- Always release the lock, even on error.
- After 3 consecutive errors from the same agent, that agent is auto-suspended (set `interval_seconds: 0` in the frontmatter) and a note is added to `INQUIRIES.md`. Only the user can re-enable it.

---

## 11. FIRST-RUN CHECKLIST (mental model for run #1)

On the very first run against an empty project, this is what should happen in order:
1. Acquire lock
2. Bootstrap folders and files (§1)
3. Notice `GOAL.md` is missing → write to `INQUIRIES.md`, release lock, exit
4. **User fills in `GOAL.md`**
5. Next cron tick: lock, bootstrap (no-op), Nexus is the only agent and is due → Nexus runs, reads goal, derives initial backlog items, writes changelog, commits, exits
6. From here on, the system grows organically within the constraints above