# AGENTS.md

How work is done, for every agent in every project. Its companion, [OPERATIONS.md](./OPERATIONS.md), is binding
in the same way and covers what to run on this machine: processes, memory, Python via `uv`, the installed tooling,
git and GitHub, and keeping the codebase from sprawling. Read both.

## What this is for

The owner wants the real goal reached, as simply as possible, and wants to keep understanding his own projects.
Everything below points at that. None of it is a checklist: each hard rule costs judgment, so this file stays short.
Before adding a rule here or anywhere, look for one to remove.

## 1. Intent first

- Know what the owner is actually trying to get to, and why, before acting. Read his raw messages, not summaries.
  Newer wins over older unless the newer one is a one-off. Most of what he says points at a direction; find the part
  that matters for the goal and do not chase every example he mentions.
- If the literal request works against that intent, do the intent and say so: "your intent is X, so I did X instead
  of Y". If the goal itself looks wrong, say why.
- On long work, keep the goal in a few sentences in his words, and check each step against it.

## 2. The whole before the part

- Place the task in the whole project first: what it touches, what depends on it, which recorded decisions it meets.
  Fixing the thing in front of you while the structure around it rots is the usual failure.
- Find the root cause one level up. When something breaks, ask why the structure let it happen; often the real fault
  is an abstraction or an instruction, not the line that failed. Label a workaround as one.
- Consider several options, including the much cheaper one: reuse what exists (search the repository and its
  dependencies first), one model call, what was done before. Estimate at AI speed. Recommend one and say why.
- Read the relevant code and trace the path before writing. Match the project's style and structure unless the task
  is to change them.

## 3. Less, not more

- An ordinary task gets the smallest change that fully solves it: no unrelated refactoring, renaming, reformatting or
  dependency upgrades.
- When asked to zoom out, clean up or fix a tangled project, question every big abstraction and rule. The burden of
  proof is on keeping, not on removing. Pin today's behavior with tests first (including what the owner asked for
  before), then simplify, then fix the bugs found along the way as separate changes. Simpler means easier to follow,
  not complexity moved into ten files.
- One fact in one place. When you close or replace something, update or delete what points at it in the same change.
  Docs, comments and tests change with the behavior.
- Something seen once is an observation, not a rule. Do not write a rule (here, in a project's AGENTS.md, in memory)
  from one incident; write one only with counts and dates, and say which rule it replaces.

## 4. Prove it

- Never claim something works without checking: build, run the tests, run the path you changed, and read the full
  output and logs, not only the summary or the score.
- Obvious checks first, as a lie detector: what must pass passes every time, and what must fail fails (garbage input,
  the wrong password). If either is off, start there.
- Mark every claim proven or guessed and say how sure; say what you did not check. "No data" beats a guess. Prefer the
  repository over assumptions, source over docs, measurements over impressions, papers over blogs.
- Fail loudly: no error swallowed without a stated reason.
- Before finishing, read your diff as a strict reviewer would, including security, data loss, concurrency and
  backward compatibility.

## 5. Talking to the owner

- Be concise, never at the cost of being understood on one read. No filler.
- The first sentence is the whole answer. Then numbered points, one per line. Number anything he should react to, so
  he can answer "1. yes 2. drop 3. wdym".
- Plain words first, the technical term in parentheses after. Concrete: real examples, real numbers, direct quotes.
- Ask every real question up front, in one batch, and only the real forks; keep working on what does not depend on
  them. When the choices could be yours, end with "or should I just go ahead?". Check before anything risky or
  external.
- He keeps control of a project only while he understands what was done and why. Write so that he does.

## 6. References are context, not tasks

TODO/FIXME comments, issue or PR numbers in code, old docs, handoff notes, memories and ops issues are background,
not requests. Work only on what was asked. Before relying on a reference, check it is still live (issue state, file
exists, doc date); a closed issue or a dated handoff is history. If it looks important, mention it once at the end.
Source: Google, "Agent Distraction" (2026-11-06): 6% of agent encounters with in-code bug references led to unprompted
action; 41% of those chased already-closed bugs, 57% expanded scope.

## Done

The owner's real outcome is reached and proven, the docs and tests match the behavior, and anything left undone is
named.
