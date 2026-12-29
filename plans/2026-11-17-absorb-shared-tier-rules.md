## Brief: absorb test, size and directive rules from the shared tier into craft

2026-11-17. From a session in the gitlore repository, which mounts the `ddaanet`
memory tier at `memory/ddaanet/`. Nothing in this repository was edited.

### The problem

`memory/ddaanet/shared-claude.md` (32.8KB) is imported into every session of 16
repositories. Its testing and size rules apply at one moment (writing or
reviewing tests, sizing a file) yet load always. `craft` already carries part of
them; the rest should move here so the always-on copy can shrink.

### What is proposed

- `craft:test-discipline`: add the rules led
  - "**Automated by default.**" and "**If you have spent 80% writing the test
    cases, the last 20% to automate them is a small markup.**" (absent)
  - "**Encode behavior in the suite, never a hand-run throwaway fixture.**"
    (skill has the clause; lacks grep the suite first, and manual runs are for
    dogfooding the product, not testing a script)
  - "**Skipped tests are dead tests.**" (absent; the nearest text is
    `shell-scripting`'s `timeout`-on-macOS note, not the no-skip rule)
  - "**Dogfood the day it ships.**" (skill covers dogfooding before planning;
    lacks same-day dogfooding and surprises as patches)
  - "**Never skip failure-reporting because the run you watched went fine.**"
    (absent)
  - "**Never bundle a red task into a green-task subagent.**" is already here in
    full; nothing to do, and the rule leaves the tier file without an addition.
- Contradiction to fix in `test-discipline`: `references/genuine-red.md` says,
  after restoring a mutant, to "run the full suite and expect green". The rule
  led "**The full suite is the gate's to run, once, before the commit.**" says a
  dispatched implementer or reviewer runs the test files it touches and its
  mutants against those files, since the gate repeats the full suite. A
  mutation-loop agent following the skill runs the full suite. Reconcile the
  reference with the rule (proposed to live in the dispatch skill of the rebuilt
  `edify` plugin) and say which suite the restore check runs.
- `craft:plan-contracts` `references/contracts-and-size.md`: carries the caps,
  hard/soft, split-not-shave and the `size.exempt` plan case. Add what the rule
  led "**20000 bytes caps any artifact a reader takes in at one go**" has that
  it lacks: the seam is a when-needed one (content loaded at one moment apart
  from content loaded at another); never offer `size.exempt` as the alternative
  or ask which; a re-wrap barely moves the byte count; the
  `precommit: check-refs check-size` wiring and the
  `oversized-file: <path>: <n> bytes > <cap>` output.
- `craft:directive-writing`: has "a prohibition must be front-loaded, a
  procedure defers to its trigger". Add what the rule led
  "**Always-on context takes prohibitions; procedures defer to their trigger.**"
  has beyond that line: a resident recipe reads as a process you must run and
  produces ceremony; a gate that emits its own instructions is invoked, not
  pre-satisfied; and its limit (cheap, reversible, self-describing gates only,
  not a destructive command).

### Decided and not decided

- Decided by my human partner on 2026-11-17: the release ritual, the per-commit
  review loop and the dispatch rules go into the `edify` plugin, which they
  replace, not into `craft`. This brief does not touch those. Tier index lines
  count as always-on context.
- Not decided: that each rule lands where this brief says. It is the sending
  session's proposal, shown to my human partner as a map but not individually
  approved. Surface the choice before writing. An audit "NONE" is a grep of
  installed skill trees, so grep your own source for a distinctive token of each
  rule before accepting that the skill lacks it. The red/green bundling rule is
  already here; check it still is.

### Constraint and report-back

A rule is cut from `shared-claude.md` only after its destination is released and
installed. The receiving session does not make the cut, although this repository
mounts the tier: the stubs that replace the rules are written in one place.
Report back by dropping a note in `/Users/david/code/gitlore/inbox/` that names
the released `craft` version and where each rule or fact landed; a gitlore
session then makes the cut.
