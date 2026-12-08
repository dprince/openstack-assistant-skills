# Producing and submitting the diff

## Make the diff

```bash
git -C <id> diff --no-color --no-ext-diff > /tmp/<id>.diff
cat /tmp/<id>.diff
```

Check before sending:

* Only intended files and lines changed; no whitespace or reformat noise
  (keep original indentation and key order).
* Size is under `maxDiffBytes` from `gitops_list_overlays`.
* No renames, copies, mode changes, symlinks or binary content. New or deleted
  files are rejected unless the overlay's profile allows them (`git add -N
  <file>` first so new files show in the diff).
* Paths are the `a/<path>` and `b/<path>` form `git diff` emits by default.
  Do not use `--no-prefix`, `--stat` or `--word-diff`.

Pass the diff text verbatim as `unifiedDiff`, including its trailing newline.
Never retype or "clean up" hunks by hand; regenerate with `git diff` instead.

## Submit

```json
{
  "title": "<short PR/MR title, optional>",
  "proposals": [{
    "id": "<overlay-id>",
    "baseCommitSha": "<the SHA you checked out>",
    "unifiedDiff": "<git diff output>",
    "rationale": "<why, what changed, expected effect, how it was verified>"
  }]
}
```

One proposal per overlay; send all overlays in one call. The rationale appears
in the PR body and commit message: plain text, within `maxRationaleChars`,
no secrets, no control characters.

## Reading the result

Per overlay: `status: "proposed"` with `proposal` (PR/MR id/url), `signed`,
`fieldChanges` and the server-computed `diff`; or `status: "error"`.

| Error contains | Meaning / action |
|---|---|
| stale or mismatched baseCommitSha | The base branch moved or the SHA was wrong. Re-run the revision lookup, re-checkout, redo the edit. |
| not allowed / path / GVK / field | Edit is outside the overlay's editProfile. Do not try to evade it; report to the user. |
| exceeds diff size | Shrink the change or split the task. |
| file creation/deletion disabled | Edit existing files only. |
| max open proposals / quota | Ask the user to merge or close existing proposals. |
| rationale / secret / unsafe text | Fix the text and resubmit once. |
| failed to apply | Diff was altered or based on another tree. Regenerate with `git diff`. |

## After submitting

Give the user the PR/MR links and the per-overlay outcome. A human reviews,
merges and promotes the SHA in Argo CD. Use `gitops_proposal_status` with
`{id, proposalId}` to report review, CI and merge state when asked.
