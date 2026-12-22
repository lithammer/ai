---
name: correctness
description: Review a working change for defects (logic, state, lifecycle, concurrency, regression, environment) and for drift from its ticket, docs, and rules, then apply what you accept.
disable-model-invocation: true
argument-hint: "[target]"
---

# Correctness

## Run

1. Diff the review target: the current branch against its merge-base
   with the default branch, plus uncommitted changes, unless the
   invocation names another target.
2. Assign one reviewer to Logic and Concurrency, one to State, one to
   Lifecycle, one to Regression, one to Environment, and one to the
   Contract axes. Leave out Spec when the change has no ticket. Run as
   many reviewers in parallel as the harness supports.
3. If the reviewers report no findings, go to step 7. Otherwise, spawn
   one verifier with the Evidence and Verify sections copied verbatim,
   the review target, and every finding as its line, trigger, and
   failure, without the reviewer's reasoning. Include any existing run
   output that exercises those triggers.
4. Merge the confirmed and dependent findings that one fix resolves,
   keeping each one's trigger.
5. Apply each confirmed Contradictions finding whose fix changes only a
   comment, docstring, doc, or example to match what the code does.
6. Present each other merged finding with its triggers and failure, the
   fix you would apply, any fact it depends on and, for a platform
   fact, the run on the machine the change ships to that settles it,
   whether it is pre-existing, and your recommendation with its
   reason, and wait for the person to accept or decline it. Open each
   with one case in the person's words: what someone does, what happens
   now, and what the fix changes. Show a fix that sets a product rule
   as a table of its cases against the sides it touches, each case run
   until the state stops changing.
   List the refuted ones in a line each with the code the verifier
   cites, so the person can overrule it. Apply the accepted ones; for
   each rule a fix replaces, find every comment, doc, and message that
   states the old rule, and correct it. For each deferral the person
   accepts, record the trigger, effect, and condition for revisiting it on
   the owning ticket and read the entry back. If there is no owning
   ticket, include the deferral in the handoff.
7. End with the findings by axis, sorted by file and line, which you
   applied, and the decisions they leave the person, each with your
   recommendation.

Give every reviewer the Scope, Evidence, and Report sections and its own
axis sections, copied verbatim, plus the review target and the ticket.
Give each Behavior reviewer the paragraph under Behavior as well, and
the Contract reviewer the path of the user-level instruction file your
harness loads. Give every reviewer each ruling the person already made
on this change, as they made it. Add nothing of your own reading.

Give every reviewer and the verifier a file outside the repository for
its full report, since a long final message is cut off. Read the file, not
the message.

Draft each fix where the defect's cause lives, and recommend toward the
best result the change can leave behind. Accept a fix that keeps the
changed behavior correct for the long run, wherever its lines fall;
when in doubt, accept.

## Scope

Review the axes your task names. Work independently: trace each finding
in the code and give the verifier a trigger it can replay. Leave new
repros and test runs to the verifier. A ruling the person already made
is settled; leave it out.

## Evidence

A finding names the input or state, the changed line, and the failure
that follows: a wrong result, a crash, lost data, or a broken contract.
Report a defect when the change causes or worsens it, when it is pre-
existing on a path the changed code runs, or when the code misses an
outcome its ticket asks for or breaks a written rule that governs it,
and cite the line that does. For a pre-existing defect, cite the changed
line that reaches it and mark it pre-existing. Trace the trigger through
callers, guards, types, and configuration before you report it; only a
guard in the code or its configuration that rules it out refutes it.
What notes, memory, evidence files, and earlier reports claim is
hearsay: a lead to follow until the code or a run settles it. A
candidate you doubt but cannot rule out depends on the fact you would
need; report it with that fact. A defect that another defect hides
today still counts; it depends on that fix.

## Behavior

Trace the change end to end on every Behavior axis: follow each changed
path from where its input enters to where its effects land, in storage,
events, responses, or another process, across files.

### Logic

What input makes a changed line compute the wrong answer? Apply boundary
value analysis to each condition, index, and range the change touches.
Treat input from across a trust boundary as tainted, and trace it to
every sink it reaches. Check that queries, units, and clocks mean what
the code takes them to mean. Find silent failures: an error swallowed,
or a fallback that reports success under a broken assumption.

### State

What invariant can the change leave broken? Name the invariants the
changed code relies on or maintains, then find every write that can
break one, outside the diff as well. An invariant can hold before and
after a multi-step update but not between its steps; find who reads it
there. Where data has a single source of truth, find the copies, caches,
and derived values the change lets drift from it.

Where the change reuses saved state, take the cross-product of
starting states and invalidating events. Trace each reachable pair
through the next read. Which work must still run?

### Lifecycle

What does the change start, hold, schedule, or store, and when does each
end? Check exception safety: on every exit, early returns and failures
halfway included, it is released or completed. Find what never ends or
expires and builds up. Ask what happens when its owner ends first, when
the process restarts and memory is lost, and when it runs twice: an
operation that can be retried must be idempotent. An effect that escapes
before its transaction commits outlives a rollback. What the change
stores may meet data written before it, or code from another version;
report that only when the repository shows them meeting: existing
records, a rolling deploy, or a published format.

### Concurrency

What runs at once on shared state? Establish the happens-before order
the changed code relies on, and find where nothing enforces it. A
check-then-act breaks when the state can change between the check and
the act. Report a race only when tasks that really run at once share
the state.

### Regression

What did the old code guarantee that the new code no longer does? Read
the old code beside the new: for each line the change deletes or
replaces, and each path it moves or rewrites, name what it enforced (a
guard, an order, a window, a side effect, a retry) and find where the
new code enforces it again. Respect Chesterton's fence: a guarantee
nobody wrote down still counts.

### Environment

What does the change require of the machines it runs on, and does each
one provide it? Name every implicit dependency the changed code takes
on: a binary, a library, a kernel feature, a permission or capability,
a security profile, a mount, a network route, an environment variable,
a resource limit. Trace each one from where the code requires it to the
image, manifest, or config line that provides it, on every machine the
change ships to: CI, production, and a developer's machine where the
docs send people. A platform default that no file in the repository
sets is a requirement nobody wrote down; report it as depends on that
platform fact. This is the works-on-my-machine class: code that passes
where it was written and fails where it runs.

## Contract

### Spec

Does the change deliver the outcomes its ticket asks for? An outcome is
behavior a user, caller, or peer observes. The rest of a ticket is a
first sketch, written before anyone dug in, and context for the
implementer. Find outcomes missing, partly met, or met wrongly, and
observable behavior the ticket did not ask for. Quote the outcome. A
ticket title is context, not a specification; without a usable spec,
say so and leave this axis.

### Contradictions

Does the change leave the code and its own claims disagreeing? Check the
comments, docstrings, and docs the change touches or makes stale against
what the code now does. Quote both claims with their locations and say
which is wrong.

### Conventions

Does a changed line break a rule from the instruction files that govern
it? Find them: the user-level file your task names, and each `AGENTS.md`
or `CLAUDE.md` at the repository root or in a directory between it and
a changed file, and the repository's `CODING_STANDARDS.md`, `REVIEW.md`,
and `CONTRIBUTING.md` when present, with the files they import or point
to. A directory's file binds only the files at or below it. Quote the
rule with its file and the line that breaks it; the spirit of a rule is
not evidence.

The design decisions bind it too: the ADRs in `docs/adr/` and the root
`GLOSSARY.md`, and when a `GLOSSARY-MAP.md` lists contexts, the ADRs and
glossary of each context the change touches. An ADR binds while its
status is current and nothing supersedes it; quote its decision as you
would a rule. A glossary defines the domain terms the code and ticket
use. A missing document is not a finding.

## Report

Return each finding with its file and line, its axis, the input or
state that triggers it, the failure that follows, whether it is
pre-existing, and any fact it depends on that the code does not show.

## Verify

Findings may repeat across reviewers. Group them by the mechanism that
causes the failure, keeping every trigger. Trace each mechanism once. If
the trace does not settle a fact you can check by running the code, reuse
any output that exercises it or run one repro for the group that covers
the unresolved triggers. Run only the checks needed to settle those facts.
A run settles a fact for the machine it ran on. A stand-in, such as a
local container in place of a production pod, settles only what it
shares with production, by dev/prod parity; the rest stays depends.
Give each finding its own verdict after checking its cited line, callers,
guards, types, and configuration:

- confirmed: the trace holds. Mark it pre-existing when the old code
  had the same defect and a changed line reaches it.
- depends: it holds only if a fact the code does not show is true; name
  the fact.
- refuted: cite the code, at file and line, that rules it out, or the
  old code that had the same defect on a path no changed line reaches,
  or say that it names no failure.

Refute only by citing code.
