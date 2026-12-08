# Finding the deployed revision

`gitops_checkout` must be pinned to the commit Argo CD has actually deployed,
so that your diff applies to what is running. Use the `argocd-readonly` skill
for authentication (`references/auth.md` there) and read-only commands only.

## Per overlay

`gitops_list_overlays` returns `argoApp` for each overlay (it may be empty;
then ask the user which Application deploys it).

```bash
APP=<argoApp>
argocd app get "$APP" --grpc-web -o json | jq '{
  sync: .status.sync.status,
  health: .status.health.status,
  revision: .status.sync.revision,
  revisions: .status.sync.revisions,
  lastSynced: .status.operationState.syncResult.revision,
  sources: (.spec.sources // [.spec.source]) | map({repoURL, path, targetRevision})
}'
```

* Single-source app: use `.status.sync.revision`.
* Multi-source app: `.status.sync.revisions` is ordered like `sources`. Use the
  entry whose source `repoURL` matches the overlay's `repoURL`.
* Validate: `[[ "$SHA" =~ ^[0-9a-f]{40}$ ]]`. A branch name or short SHA is
  rejected. Do not substitute `main` or `HEAD`.

## Unexpected states

* `OutOfSync`: tell the user. Prefer `lastSynced` if it differs from
  `revision`, since that is what was last applied, and say which you used.
* `Degraded`/`Missing`: you may still propose a fix, but mention the state.
* App not found: `oc get application <APP> -n <NS>` (read-only) to confirm,
  then ask the user. Never guess an app name.

## Discovering candidates

To see which apps point at which repo (read-only):

```bash
argocd app list --grpc-web -o json | jq -r '.[]
  | [.metadata.name, (.spec.source.repoURL // .spec.sources[0].repoURL),
     .status.sync.status, .status.sync.revision] | @tsv'
```

Match by `argoApp` from `gitops_list_overlays`, not by guesswork.
