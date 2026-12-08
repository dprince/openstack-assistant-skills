---
name: gitops-propose-changes
description: Propose changes to RHOSO GitOps overlays end to end - find the Argo CD deployed revision, check out the matching overlay locally via the gitops MCP tools, edit it, and submit the diff as a policy-gated PR/MR
user-invocable: true
allowed-tools: ["Bash", "Read", "Edit", "Write", "Grep"]
---

# GitOps: propose changes as patches

Change GitOps-managed config by editing a local snapshot and submitting a diff.
You never push to Git and never merge. The `gitops_*` MCP tools (may be shown
as `<extension>__gitops_checkout`) re-apply, validate and sign your diff
server-side, then open a PR/MR for a human. Nothing deploys until a human
merges and promotes the SHA in Argo CD.

## Workflow (do the steps in order)

1. **List overlays.** Call `gitops_list_overlays`. Note each overlay `id`,
   `argoApp`, `allowedPaths`, `maxDiffBytes` and `maxOpenProposals`. Pick only
   the overlays the task touches. If none fit, stop and say so.
2. **Get the deployed SHA** for each chosen overlay's `argoApp` using the
   `argocd-readonly` skill (read-only commands only, never `--refresh`). See
   [revisions](references/revisions.md). The SHA must be 40-char lowercase hex.
3. **Check out.** Call `gitops_checkout` with `{overlays:[{id, deployedCommitSha}]}`,
   then run each returned `downloadCommand` in your shell, in a fresh empty
   directory. It downloads, extracts and makes a git baseline in `./<id>`.
   Do not decode base64 by hand. See [checkout](references/checkout.md).
4. **Edit** inside `./<id>` with minimal changes. Stay within the
   overlay's allowed paths and fields; do not rename, delete, add or chmod
   files unless the task requires it (the server usually rejects them).
5. **Diff.** `git -C <id> diff --no-color --no-ext-diff`. Review it. It must
   contain only intended changes. See [submit](references/submit.md).
6. **Submit.** Call `gitops_submit_patches` with `{title, proposals:[{id,
   baseCommitSha, unifiedDiff, rationale}]}`. `baseCommitSha` is the SHA you
   checked out; `unifiedDiff` is the exact `git diff` output.
7. **Report** each PR/MR link, per overlay status and any error. Use
   `gitops_proposal_status` to check review/CI state when asked.

## Rules

* Never run `git push`, create commits for submission, or merge. Submission
  happens only through `gitops_submit_patches`.
* Never put secrets in diffs or rationale; the server rejects them.
* On error, read the message, fix the cause and resubmit once. Do not retry
  blindly or loop. If it persists, report it to the user.
* Overlays are independent: partial success is normal, report each one.
* Local scratch work is fine; your edits grant no authority. The server
  enforces policy regardless of what you send.
