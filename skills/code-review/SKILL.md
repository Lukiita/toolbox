---
name: code-review
description: Reviews the branch diff against its base, uncommitted changes included — BEFORE the PR exists, no PR needed. Independent reviewers in parallel (bugs, security and performance twice over; project rules, new patterns and out-of-scope drift; intent-vs-commits when there is no tlc flow), a confidence triage that drops false positives, and a deterministic base-divergence check. Use whenever the user asks for a code review, "revisa o que eu mudei", "olha esse diff", "tem bug nisso?", before opening a PR, or when an automated flow needs a review before the PR. Also when the user finishes an implementation and is about to commit or open a PR — reviewing before is cheaper than after. Do NOT use to review someone else's PR already open on GitHub (that is `/review`), nor to check that an implementation fulfils a spec (that is tlc-spec-driven's Verifier).
---

# Code review of the diff, before the PR

Runs on everything the branch changed since it left the base: the commits, what
is staged or edited and not committed yet, and new files git does not track. No
open PR required, which makes it usable inside a pipeline and in any project.

Two properties drive everything here:

**Precision matters more than coverage.** A review that points at ten things of
which three are real costs more attention than it saves — the reader learns to
ignore it. Hence the triage in step 4 and the "what not to flag" list.

**Reviewer and judge are separate roles.** The reviewers read the diff without
knowing about each other, and the parent reads it only after they have reported
— whoever sees the diff first forms an opinion and ends up defending their own
findings instead of judging the reviewers'. So the parent passes the *command*
along, and loads the diff only at triage.

## Process

### 1. Scope, without loading the diff

```bash
BASE="${1:-main}"                                  # origin/main if the local branch has diverged
MB=$(git merge-base "$BASE" HEAD) || exit 1        # a bad ref fails here, not inside the agents
echo "$MB"                                         # the hash the next steps need
git diff --stat "$MB"                              # commits + staged + unstaged, summary only
git ls-files --others --exclude-standard           # new files, not in any diff yet
git log --oneline "$MB"..HEAD
git status --short                                 # what is not committed
```

Run it from the repo root: `git ls-files` lists only the current directory down.

`git diff <merge-base>` compares the common ancestor with the **working tree**. A
change that landed on the base after the fork does not pollute it, and work not
committed yet is in it; `<base>...HEAD` stops at the last commit and calls a
branch with only uncommitted work empty. Untracked files are in no diff: list
them, and read each one whole, as added lines. Do not `git add` to make them
show up — the index is the user's.

Shell variables may not survive from one command to the next. From here on
`<MB>` is the hash printed above: write it out. A lost variable does not always
fail — `git log ..HEAD` returns nothing and reads as "no changes".

When the user or the caller asks for the commits only, use `git diff <MB> HEAD`
throughout and skip the untracked files.

**Do not run `git diff` without `--stat` here.** The full diff enters your
context only at triage (step 4), after the reviewers — before that it turns you
into one more reviewer, and the judge stops being independent.

Empty diff **and** no untracked file: say so and stop. Over ~1,500 lines,
untracked files counted: **do not slice it yourself** —
state the size and ask which area to start with. Automatic slicing multiplies
the cost and, worse, separates files that talk to each other, losing exactly
the bug that spans two files.

### 2. Base divergence (deterministic, no agent)

```bash
{ git diff --name-only -z <MB>; git ls-files --others --exclude-standard -z; } |
  xargs -0 git log --oneline <MB>..<base> --
```

Commits here mean: **the base gained changes in the same files after you
forked.** The merge will conflict, and a lazy resolution can undo a fix that is
already on the base. Anything returned is a finding — and it comes for free,
no model involved.

### 3. The lenses

Two fixed lenses — **bugs** and **project rules** — and a third, **intent**,
that runs only in a project without the tlc flow. Each lens is one agent, and
the bug lens runs in **two independent agents**: different runs find different
bugs, and the triage in step 4 filters the union. The separation is about
independence, not cost: a reviewer hunting bugs must not be primed by the rule
list, the rules reviewer must not be distracted by the bug, and neither may see
the other's findings before triage.

**With sub-agents:** one message, one Agent call (`general-purpose`) per
reviewer — three, or four with the intent lens. **Pass the diff command, not
its content** — `git diff <MB>` with the hash written out, plus the untracked
paths to read whole — each one runs it on its own. While they run, prepare
the triage without touching the diff: read the repo's written rules
(`AGENTS.md`/`CLAUDE.md`) and the step 2 result — that is what you will need to
confirm the findings.

**Without sub-agents** (a model or runtime without that capability): read the
diff **once** and run the lenses in sequence, in the same session, with the
same 400-word cap each — the bug lens once only: repeating it in the same head
is not independent. What is lost is the independence — reviewer and judge
become one head — so at triage treat your own findings as someone else's:
confirm each against the file, and reopen only what the diff does not show.

Do not improvise a third path: without sub-agents, it is sequential in the same
session.

Ask each reviewer for: findings as `file:line`, what is wrong, why. **400-word
cap.** The cap is not only output economy: a reviewer on a short budget
prioritises, a reviewer without one drifts into minutiae.

**Reviewer A — bugs, twice over.** Reads the diff hunting for what bites:
inverted condition, off-by-one, unhandled `null`/`undefined`, missing `await`,
swallowed error, race, unreleased resource, a value leaking where it should not.

Then a second read as an **attacker**: input reaching a query, shell, path or
HTML unescaped; a route or use case missing its authorization check (an id from
the request trusted to belong to the caller); a secret or personal data in code,
a log line or an error message. And as the **on-call** engineer: a query or
external call inside a loop, an unbounded list loaded into memory, a missing
timeout on an external call. Security and performance ride in this lens instead
of their own agents because they are the same act — following a value to where
it bites — and a separate agent would re-read the same diff for the same thread.

Runs in **two agents with the same prompt**, unaware of each other. Do not merge
the reports or drop duplicates before triage: a finding both brought is signal,
and counts in its favour in step 4.

Give them the step 2 result as context, if any.

> Ask explicitly that it **follows the thread across files** when a value leaves
> one and lands in another. An expensive bug rarely fits in one file — the
> classic is the getter that swallows the error and the caller that treats the
> `null` as "not found".

**Diff touching SQL, a query builder or a migration** (visible in `--stat` and
in the file names): add to Reviewer A's prompt — "load
`<skill-dir>/../sql-quality/references/review-checklist.md` and apply the
checklist to the SQL part of the diff, in its order: injection and unbounded
scans first". `<skill-dir>` is the directory that contains this `SKILL.md`:
write the path resolved, a reviewer does not know where this skill lives. It
goes into both Reviewer A prompts — SQL is bug hunting, not a separate lens, so
it gets no agent of its own.

**Reviewer B — project rules.** Checks the diff against the repo's written rules
— `CLAUDE.md` / `AGENTS.md`, at the root and in the touched directories — and
`.specs/capabilities/` when the repo runs tlc-spec-driven: its `AGENTS.md` names
the tlc flow, and without that line it is tlc-spec-driven. A repo running
tlc-spec-lean keeps no capabilities, so a folder left there is stale - skip it.
Six questions:

1. Was a written rule violated? **Quote the rule verbatim** — a rule that cannot
   be quoted probably does not exist.
2. Does the change break a scenario guaranteed in `.specs/capabilities/`? Those
   files say what the system promises today; breaking one silently is the most
   expensive regression there is.
3. Strong connascence crossing a feature/module boundary? A magic value repeated
   in two places (connascence of *meaning*), a fragile order of positional
   parameters (*position*), a duplicated algorithm that must change together
   (*algorithm*) — flag it naming the type and the refactor to the weaker form
   (named constant, named object, single source). Inside the same module,
   tolerate it: strong connascence close by is less of a smell than the same
   thing spread out.
4. A Fowler smell the diff **introduces**? Load
   `<skill-dir>/references/smells.md` (twelve smells, each
   "what it is → how to fix") and flag it naming the smell and quoting the
   hunk. A written repo rule overrides the baseline; it is always a judgement
   call, never a hard violation — and what lint already catches does not count.
5. A **new pattern** the codebase did not have? A design pattern, abstraction
   layer, base class, library or folder convention with no precedent in the
   neighbouring code and nothing recording the choice — an ADR (`docs/adr/`),
   an AD-NNN (`.specs/STATE.md`), the feature's `design.md`, or a `Landing`
   row in its `plan.md` (tlc-spec-lean). Report it as
   "new pattern: <name>" — a decision for a human, not a defect: the next agent
   will copy it as convention, so someone must choose to adopt it. Step 4 keeps
   these apart from the scored findings.
6. A hunk **outside the change's purpose**? Read the purpose first: the full
   commit messages (`git log --format='%h %B' <MB>..HEAD`) and, when
   `.specs/features/` exists, the spec of the feature the commits name
   (`spec.md`, or `plan.md` in tlc-spec-lean). A
   touched file nothing there explains — a deleted queue, a schema or config
   change, a rewritten neighbour function, a refactor hitching a ride — is
   drift: the agent passed through and altered what it was not asked to. Files
   the tlc flow itself writes (`.specs/STATE.md`, the feature's own artifacts,
   and `.specs/capabilities/` in tlc-spec-driven) are in scope by definition. Quote the hunk and say
   which purpose it fails to serve. Uncommitted work has no message yet: its
   purpose is what the user asked for, which the parent states in this prompt in
   one line. Without that line, a hunk is not drift for lacking a message.

Without the files behind questions 1 and 2, the other four and common sense
remain: a convention established in the neighbouring code beats your
preference.

**Reviewer C — intent (only without tlc).** If the repo has no `.specs/` — that
is, no Verifier will check the implementation against a spec — a third reviewer
compares the diff with what the commits say (`git log <MB>..HEAD`, full
messages; the PR description, if there is one) and, for uncommitted work, with
the parent's one line on what the user asked for. With neither, it does not run.
Two questions:

1. Is something the message promises missing? Half-done work, a new `TODO`, an
   error path the commit claims to handle and does not.
2. Any leftovers? Debug logging, dead code, a test flag.

What got in without being asked is Reviewer B's question 6 — it runs with or
without tlc, since the Verifier checks the spec was met, not that nothing else
changed.

Quote the commit-message or request line in each finding. With `.specs/`
present, this lens **does not run**: that is tlc's independent check — tlc-spec-driven's
Verifier, with per-criterion tracing and a discrimination sensor, or
tlc-spec-lean's reviewer, reading the request sentence by sentence against
what was built — duplicating it creates contradictions between layers.

### 4. Triage — yourself, no new agent

You are the judge: you hold the conversation context (what the change *meant*
to do), which no new agent would have. Now load the diff — `git diff
<MB>` and the untracked files, in full if they fit the step 1 limit; above that,
only the files cited in the findings. It decides the most common 0: "already
there before this diff".

First merge duplicates: same `file:line` and same problem is **one** finding,
and note how many reviewers brought it. Then score each finding 0 to 100:

- **0** — false positive, or a problem that existed before this diff.
- **25** — might be real, could not confirm.
- **50** — real and confirmed, but a nitpick or vanishingly rare.
- **75** — real, confirmed, happens in practice. Matters.
- **100** — certain; the evidence confirms it directly.

Confirm before scoring high: the hunk shows what changed, the file shows what
remains — open the cited file when the diff is not enough. A score without
evidence is a guess with a number on it. A finding that cites a project rule
requires checking that the rule says that. A finding both Reviewer As brought
independently starts with evidence in its favour — confirm anyway: two
identical guesses are still a guess.

**Keep the ≥ 75.** The cut sits exactly on "real, confirmed, happens in practice":
what matters is reported, and a nitpick or an unconfirmed suspicion is not. Every
surviving item should deserve action, so the list gets read instead of skimmed.

A "new pattern" (Reviewer B, question 5) skips the score: it is not a defect,
so "how real is the bug" does not measure it. Confirm only that the pattern is
new — no precedent in the neighbouring code, no ADR/AD/`design.md` recording it
— and list it under **Decisions for a human**. An unconfirmed one is dropped
like any other finding.

### 5. Report

The report is state of the *branch*, not of the code, so it lives outside the
working tree — the same home `pr-review-triage` uses for PR state, one level
up. A file in the repo root rides into the next `git add .`, and git history is
not asked to keep review state.

```bash
STATE="${XDG_STATE_HOME:-$HOME/.local/state}/code-review"
SLUG=$(git remote get-url origin 2>/dev/null | sed -E 's#^.*[:/]([^/]+)/([^/]+)$#\1/\2#; s#\.git$##')
BRANCH=$(git branch --show-current)
OUT="$STATE/${SLUG:-$(basename "$(git rev-parse --show-toplevel)")}/${BRANCH:-$(git rev-parse --short HEAD)}"
mkdir -p "$OUT"                                   # the report: $OUT/code-review.md
```

No remote → the directory name stands in for `<owner>/<repo>`; detached HEAD →
the short sha stands in for the branch. A re-run on the same branch overwrites
the previous report.

Write `$OUT/code-review.md` and end with a line that is exactly `REVIEW: CLEAN`
or `REVIEW: FINDINGS` — an automated step downstream usually reads it.

**A caller that asks for another file name or another closing line wins**: write
to their name and close with their marker instead of these. The format below
still holds — what changes is the label, not the content. Without this, a
pipeline node with its own artifact contract would inherit two incompatible
endings and have to choose which one to disobey.

Write the report body in the language the user works in (for Lucas, Brazilian
Portuguese with technical terms in English); the closing marker stays exact.

```markdown
# Code review — <branch> vs <base>

<N> file(s), <M> line(s), <U> file(s) with uncommitted changes. Lenses: bugs ×2, rules[, intent].

## Findings (<K>)

### 1. <what is wrong, in one line>
- **Where**: `path/file.ts:42`
- **Why**: <the reason, quoting the rule or the evidence>
- **Confidence**: 90

## Decisions for a human (<D>)
<one line per new pattern: `file:line` — the pattern — "adopt, or revert?">

## Dropped at triage (<J>)
<one line per item with its score — shows what was considered and why it fell>

REVIEW: FINDINGS
```

In the conversation return only the summary: how many findings, their titles,
the file path. The report is meant to be read in the file, not pasted into the
terminal.

## Examples

**1. Nothing committed yet.** "Revisa o que eu mudei", on a branch with no commit:
`src/order.ts` edited, `src/discount.ts` new.
`git diff <MB>` shows `order.ts`, `git ls-files` shows `discount.ts`; the
reviewers get the command and the path. Both Reviewer As report that
`discount.ts:14` divides by `items.length`; the parent opens the file, finds no
guard, and finds the caller in `order.ts:52` passing an empty cart.

```markdown
### 1. Discount on an empty cart becomes `NaN`
- **Where**: `src/discount.ts:14`
- **Why**: divides by `items.length`; `order.ts:52` calls it before the empty-cart
  check. Both bug reviewers brought it; confirmed in the file.
- **Confidence**: 100
```

**2. On the cut.** A reviewer reports that `UserRepository.find` catches every
error and returns `null`, and `login.ts:30` answers "user not found" to `null`. The
parent confirms both lines: a database timeout tells a real user the account does
not exist. It takes a timeout to happen, and timeouts happen: **75, reported**.

**3. Below the cut.** Same diff, three more findings, all under *Dropped at triage*:

```markdown
- 50 — `report.ts:88` sorts the list twice: real, on a list of at most 12 items
- 25 — possible race in `cache.ts:20`: no caller found that runs it concurrently
- 0 — missing `await` in `mail.ts:9`: already there before this diff
```

With only these three, the report ends in `REVIEW: CLEAN`.

## What NOT to flag

This is half the quality of the review. Do not flag:

- **What lint, typecheck or tests catch.** They run in the gate; commenting is
  noise. Do not run the build yourself.
- **A pre-existing problem**, on a line this diff did not touch.
- **Test coverage, unmet spec, weak test.** In a project running the spec-verify
  flow that is the independent checker's job (tlc-spec-driven's Verifier,
  tlc-spec-lean's reviewer). Duplicating it creates contradictions between layers.
- **Style nitpicks** a senior would not raise in a real review.
- **Your preference** against an established project convention.
- An odd but **clearly intentional** change within scope.
- Something silenced on purpose in the code (`eslint-disable` with a reason,
  etc.).

In genuine doubt, prefer not to flag: the review runs again on the next diff,
but trust lost in it does not come back.

## Headless use

In a pipeline nobody answers. So: ask nothing, write the report, return the
summary. Empty diff or missing base: state the reason and finish without error.
Diff too large: review the highest-risk files (database, money, authentication,
public routes) and **record in the report what was left out** — an honest cut
beats an expensive slicing.
