---
name: done
description: Audits the current session when asked whether everything is done or ready to close. Reports accomplishments, hands off remaining work for /sisyphus-direct, or verifies safe cleanup before declaring closure readiness.
---

# Done

Report in this chat. Audit the session; do not silently resume implementation, start a goal, or delete the session.

1. List the user's objectives and corrections. Reconcile them with open promises, relevant goal/task state, delegated work, changes, and required builds, tests, examinations and reviews. Use evidence for the current revision. Treat missing context, unchecked requirements and unresolved failures as gaps, not passes. Do not invent new requirements or adopt other sessions' work.
2. Summarize **Accomplished** (deliverables and evidence) and **Remaining** (gaps, blockers or "none"). Do this on both paths below.
3. If any work or required verification remains, preserve anything needed to finish it. Give the handoff below; stop without claiming closure.
4. Otherwise, inventory session-owned build products, branches and worktrees. Separate deliverables to retain from disposable artifacts. Before removing an exact target, establish ownership, disuse, authorization under project policy, and lack of unique work. For Git, check reachability in a retained ref, tracked changes, untracked and ignored files, and other sessions or processes using the checkout. Never force removal, broadly clean a tree, discard unique work, or remove a shared or active checkout (including this session's current worktree). Operate from outside any worktree being removed. If in doubt, preserve the target.
5. Remove only confirmed disposable targets. Recheck exact paths, worktree registrations and branch refs as applicable. Report what was removed, retained by design, or blocked, and why. If required cleanup remains, give the handoff; a future human action is not completed cleanup. Only when nothing required remains, state: **This session is ready to be closed and deleted.** Leave session deletion to the user.

## Handoff for remaining work

Provide one self-contained text block to paste as the argument to `/sisyphus-direct` for a pi-goal-x project. Fill in specifics, not placeholders. Include only outstanding objectives; distinguish implementation from missing evidence. Do not execute the command.

```text
Objective: [outcome]
Context: [relevant paths, state and evidence already available]
Ordered steps: [actions in dependency order; include remaining cleanup last]
Success criteria: [observable evidence, tests and reviews needed]
Boundaries and constraints: [what to preserve; authorization limits]
If blocked: [decision needed, who owns it, and safe stopping point]
```
