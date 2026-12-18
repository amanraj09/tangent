# Tangent — Design

Date: 2026-12-18
Status: approved 2026-12-19

## 1. Intent

When you brainstorm with an AI coding agent, one discussion keeps splitting:
you weigh options, dig into one, and a question there opens another. Chat is a
single scroll, so the shape of that thinking is lost. Branches get abandoned
half-explored, decisions are forgotten, and a new session (or a different
agent) can't see where things stand.

Tangent records those branches as they happen and shows them as a map. Each
node is one branch of discussion with its topic, summary, conclusion, notes and
status. One map covers a whole project, across sessions and across agents.

It is for one developer working with any MCP-capable agent (Claude Code,
Cursor, Codex, Windsurf, …) on their own machine.

## 2. Goals, non-goals, anti-goals

**Goals**
- Capture branches automatically: the agent notices a topic switch and records
  it without being asked.
- One map per project that every agent and session adds to.
- When a session starts, the agent can pick up a parked branch or start fresh.
- A visual map: nodes with a one-line summary; click a node for full detail.
- Work with most MCP agents, not one.

**Non-goals (v1)**
- Sharing a map with a team, sync, accounts, or a hosted server.
- Merging or moving nodes in the UI.
- Tangent calling an LLM itself, or needing any API key.
- Reading agent transcript files from disk.

**Anti-goals (failure even if it "works")**
- A noisy map: every small detour becomes a node and the map stops being trusted.
- Noticeable drag on the agent: large token overhead or slow, chatty tool calls.
- Lock-in to one agent's private features for the core behaviour.
- Losing or corrupting the map when several agents write at once.

## 3. Approaches considered

| | Approach | Trade-off |
|---|---|---|
| **A (chosen)** | **The agent reports, Tangent stores.** A Python MCP server exposes a few tools and instructions; the agent detects switches and writes summaries; Tangent stores them in SQLite. | Works in any MCP agent, no API key, small token overhead in the agent's own model. Reliability depends on the agent following instructions; mitigated in §6. |
| B | Agent only marks switches; Tangent calls its own LLM to write summaries in the background. | Consistent summaries, but needs an API key and per-branch cost, and still depends on the agent noticing switches. |
| C | Tangent reads agents' transcript files and detects branches with an LLM afterward. | Fully automatic, but transcript formats differ per agent and change without notice; only a few agents supported; needs an API key. |

A was chosen because it is the only approach that works across agents with no
extra cost or setup. Its weakness (missed switches) is handled by reminders, a
project rules file, an optional Claude Code hook, and cheap fixes on the map.

## 4. Concepts

- **Project**: the folder an agent works in, resolved to the top of its git
  repository if it is inside one. One project has one map.
- **Branch (node)**: one sustained discussion of a distinct topic. Branches
  form a tree; any branch can have child branches.
- **Root**: every project has one implicit root node, named after the project
  folder. Top-level branches hang off it. It cannot be deleted.
- **Session**: one running connection between an agent and Tangent. Each
  session has its own "current branch" pointer, so two agents working on the
  same project at once don't move each other's position.

## 5. What counts as a branch (the agent's rules)

These rules are the heart of Tangent. They are written into the MCP server
instructions and the project rules file (§6), close to this wording:

1. **A branch is a deviation from the *current* discussion** that becomes a
   sustained topic of its own: something that takes several exchanges to
   explore. It is relative to where the discussion is now, not to where the
   session began.
2. **Too small to be a branch:** one-line fixes, factual questions, quick
   clarifications, anything settled in one or two replies. These stay in the
   current branch; if one yields something worth keeping, add it as a note.
3. **Chores are not captured at all:** repository setup, git configuration,
   installs, pushing, environment fixes. No node, no note.
4. **Project basics are one branch:** name, tech stack, styling and similar
   setup decisions are recorded together in a single node, not one node each.
5. **Each option that is actually discussed is its own branch**, as a child of
   the node where the options were laid out. Follow-up questions about an
   option go *inside* that option's node as notes, not as child nodes. Options
   that are mentioned but never explored are listed in the parent's notes.
6. **Returning to an earlier topic switches back to its existing node**; it
   does not create a new one.
7. **The user can force it:** "log this as a tangent" (or similar) starts a
   branch regardless of the rules above.

Reference example — a session discussing this very design maps to:

```
Tangent: the idea
├── Project basics                [concluded] name · MCP · Python + Streamlit · SQLite
├── What Tangent tracks           [concluded] branch definition · records · scope · joining
└── Build approach                [concluded: A] notes: B and C considered, not explored
    └── Option A: agent reports   [concluded] notes: token cost · inline summaries · detection
```

## 6. Capture: how the agent detects and records

**When detection happens.** At the start of each turn, when the agent reads the
user's message, it compares the message with the current branch and decides:
stay, start a new branch, or switch back to an existing one. When it leaves a
branch whose discussion is finished, it saves that branch's summary and
conclusion. Agent-initiated drift during long autonomous work is a known weak
spot; the rules ask the agent to log it but v1 does not promise to catch it.

**Summaries are written inline.** The agent writes them as part of its normal
reply, as a visible tool call. There is no background processing.

**Keeping the rules alive in long sessions.** MCP instructions are loaded once
and fade as context grows. Three counters:

1. **Every tool result carries a reminder**: a short footer such as
   `Tangent · current: "Option A: agent reports" (open)`.
2. **Project rules file** — `tangent init` adds a short, marked block with the
   §5 rules to the project's agent rules files, which most agents load into
   every session. See §9.
3. **Claude Code hook (optional)** — `tangent init --claude-hook` installs a
   `UserPromptSubmit` hook that adds one short line to each user message,
   prompting the agent to check for a branch switch against its current
   branch. Other agents rely on 1 and 2.
   *(Builder's call, settled in review)* The hook runs `tangent hook`, invoked
   as `uvx --from tangent-mcp tangent hook` so it works without `tangent` on
   PATH. It is installed in `.claude/settings.local.json` (personal, not
   committed), never the shared `.claude/settings.json`. The hook cannot see
   which MCP session it belongs to, so it does **not** name a branch; it only
   tells the agent to check its own current branch.

## 7. Session start (option B)

On its first Tangent call in a session (the server instructions tell it to call
`tangent_status` before anything else), the agent receives a compact list of
the project's open and parked branches. If the user's first message matches
one, the agent switches to it and continues there. Otherwise it starts a new
branch under the root once the discussion becomes a sustained topic. If unsure,
it does not guess a match.

The list is capped to keep tokens low: at most 20 branches, most recently
updated first, one line each (id, title, status, short summary). Full detail is
fetched only on request.

## 8. Data recorded

**Branch**
| Field | Notes |
|---|---|
| id | short, stable, human-typeable (e.g. `b7`, sequential per project) |
| parent_id | null only for the root |
| title | the topic, a few words |
| short_summary | one line, shown on the map node |
| summary | a paragraph; written when the branch ends, may be updated |
| conclusion | what was decided or learned; may be empty while open |
| status | `open`, `concluded`, or `parked` |
| created_at, updated_at | timestamps |
| created_by_agent | the client name the agent reports to MCP (e.g. `claude-code`, `cursor`) |
| created_in_session | session id |

**Note** (many per branch): id, branch_id, text, created_at, agent, session.

**Session**: id, agent name, started_at, last_seen_at, current_branch_id.

Storage is SQLite at `<project>/.tangent/tangent.db`, WAL mode with a busy
timeout so several agent sessions can write at once. `tangent init` adds
`.tangent/` to the project's `.gitignore`.

## 9. Interfaces

### 9.1 MCP tools

Kept few and terse; descriptions are short to save tokens. Every result ends
with the current-branch footer (§6).

| Tool | Purpose |
|---|---|
| `tangent_status()` | Session start and orientation: current branch for this session + capped list of open/parked branches. |
| `start_branch(title, short_summary, parent_id?)` | Create a branch and make it current. Parent defaults to the current branch. |
| `switch_branch(branch_id)` | Make an existing branch current (returning to an earlier topic). |
| `close_branch(summary, conclusion, status, branch_id?)` | Save summary and conclusion; `status` is `concluded` or `parked`. Defaults to the current branch; current moves to its parent. |
| `add_note(text, branch_id?)` | Record a finding, an unexplored option, or a small detour worth keeping. |
| `get_branch(branch_id)` | Full detail of one branch, including notes and child titles. |
| `find_branches(query)` | Search all branches (any status, no cap) by title, summary and notes; returns up to 10 one-line matches. For "back to X" when X isn't in the `tangent_status` list. |

*(Builder's call, settled in review)* `switch_branch` on a `concluded` or
`parked` branch sets it back to `open`.

**Status rules (decided by the user).** Every branch starts `open`. Status
changes only when the agent calls `close_branch` (to `concluded` or `parked`),
when the user edits it on the map, or when `switch_branch` reopens it. Leaving
a branch without closing it — by `switch_branch` or `start_branch` elsewhere —
leaves it `open`; nothing is parked automatically. "Open" therefore means "not
yet closed", not "being discussed right now"; the per-session current pointer
says what is being discussed now.

Server instructions contain the §5 rules plus: call `tangent_status` first;
keep `short_summary` to one line; write summaries when leaving a branch, not
on every message.

### 9.2 Command line

| Command | Does |
|---|---|
| `tangent serve` | Run the MCP server over stdio (what agents launch). |
| `tangent init [--claude-hook]` | In the current project: create `.tangent/`, add it to `.gitignore`, add the rules block to existing agent rules files (`AGENTS.md`, `CLAUDE.md`, `.cursor/rules/tangent.mdc`; create `AGENTS.md` if none exist), and print the MCP config snippet for common agents. Idempotent: the rules block sits between marker comments and is replaced, not duplicated. |
| `tangent ui [path]` | Open the Streamlit map for a project (default: current project). |

### 9.3 Project resolution (server)

In order: the `TANGENT_PROJECT` environment variable; the first workspace root
the client reports through MCP roots, if supported; the server's working
directory. The result is resolved to its git top-level if inside a repository.

*(Builder's call, settled in review)* **When `.tangent/` is created:**
- Inside a git repository: created automatically on first use, so capture
  works even if `tangent init` was never run.
- Outside a git repository: only if `.tangent/` already exists there (from
  `tangent init`) or `TANGENT_PROJECT` points at it. Tangent never creates a
  database in the user's home folder or other non-repo folders on its own.
- Otherwise tools return a short error explaining `tangent init` and
  `TANGENT_PROJECT`, and the agent carries on without Tangent.

Because the project is resolved per session, one global MCP config entry
works for every project; `tangent init` prints that global snippet.

## 10. The map (Streamlit)

- **Tree view** of the project's branches from the root. Each node shows its
  title and short summary, colored by status (open / concluded / parked). The
  most recently active branch is highlighted as "current".
- **Click a node** to open a detail panel: title, status, summary, conclusion,
  notes (newest first), parent and children, who created it and when.
- **Light editing** in the detail panel: change status, edit title, short
  summary, summary and conclusion, add or delete notes, delete a branch. A
  branch with children asks for confirmation and deletes its subtree.
- **Live-ish updates**: the view refreshes every few seconds so new branches
  appear while an agent works.
- Read-only to the MCP side: the UI writes only through the same storage
  layer the server uses.

## 11. Constraints

- Python 3.11+. Packaged as `tangent-mcp` on PyPI (the name `tangent` is
  taken); command name `tangent`. Runnable with `uvx tangent-mcp serve`.
- Official MCP Python SDK. Streamlit for the UI.
- *(Builder's call, settled in review)* Streamlit is an optional extra
  (`tangent-mcp[ui]`) so agents launching `tangent serve` don't pull in
  Streamlit and its heavy dependencies. The map is opened with
  `uvx --from 'tangent-mcp[ui]' tangent ui`; `tangent ui` without the extra
  prints that command.
- Local only. No network calls, no API keys, no telemetry.
- Token overhead target: tool definitions + instructions ≲ 2,000 tokens;
  `tangent_status` ≲ 100 tokens per listed branch.
- MIT license.

## 12. Success looks like

- In a week of normal use on one project, the map shows the real discussions
  at roughly the granularity of the §5 example: few enough nodes to read at a
  glance, no chores, no one-liners.
- Starting a new session (in any agent) and saying "back to X" continues the
  right branch.
- Two agents open on the same project at once both record without errors.

## 13. Left to the builder

- Tree rendering component (e.g. `streamlit-flow` or `streamlit-agraph`), with
  an indented-list fallback if the component misbehaves.
- Exact module layout, schema details, and id format beyond §8.
- Exact wording of instructions and tool descriptions, within §5 and §11.
- Refresh interval for the UI.
- Testing approach (test-first, per the project's process).
