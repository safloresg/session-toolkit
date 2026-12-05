---
name: summary
description: Show four session status tables on explicit request.
disable-model-invocation: true
---

Summarize the active objective in one sentence, including its ticket link when known.
Use the whole current thread and its existing handoff or private review register when available.
Carry forward every change awaiting integration, including work from before a detour.
Use the conversation's language.

Render four compact Markdown tables in order, with these headings and columns.

1. **Local changes** — component, absolute review path in the user’s preferred review format, branch, review status, Git integration. Put pending work first, with the original deliverable first among pending items. Bold the review label only for a diff ready for human review. Include changed-file links or a linked complete inventory for a large diff. Put retained copies and local settings below. Distinguish this turn's changes from the last verified state.
2. **Next steps** — concrete action, owner, status or dependency. Include validation evidence and blockers alongside the affected action.
3. **Decisions needed from you** — specific decision, recommendation, when needed. Keep design, Git and deployment approvals separate.
4. **PRs/MRs** — repository, link, verified status. Distinguish an empty session inventory from the state of the remote repository.

Use a single “None” row for an empty group. Mark unknown facts unverified and qualify historical evidence. Use authorized read-only checks when needed. Keep pending changes visible until integration is verified or the user explicitly closes them. A summary request only produces the report.

Respect the user's preferred review surface. For an Emacs/Magit user whose terminal intercepts local links, render the worktree path, changed files and inventory paths as plain code text. Keep the summary in the conversation and leave the file sidebar closed. If the user subsequently asks to open a worktree in Magit, launch the desktop editor directly in that worktree. Show each worktree's full filesystem path once, as literal copyable text.
