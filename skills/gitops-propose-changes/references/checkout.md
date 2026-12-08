# Checking out overlays

Call `gitops_checkout` once for all chosen overlays:

```json
{"overlays":[{"id":"<overlay-id>","deployedCommitSha":"<40-hex>"}]}
```

Each result is either `status: "error"` (read `error`; commonly the SHA is not
a commit on the overlay's protected base branch) or `status: "ok"` with a
`downloadCommand`.

## Run the command

Work in a fresh, empty scratch directory so overlays do not mix:

```bash
WORK=$(mktemp -d) && cd "$WORK"
# paste each downloadCommand exactly as returned
```

It streams the archive through the local auth proxy
(`${MCP_PROXY_URL:-http://127.0.0.1:9100}`), extracts into `./<id>`, and creates
a baseline commit. Verify: `git -C <id> log --oneline` shows one
`baseline <sha>` commit and `git -C <id> status --short` is empty.

The tarball contains only the overlay's `allowedPaths`, with repo-relative
paths, so diffs generated here apply cleanly on the server.

## Failures

* `curl` HTTP 4xx prints the server's reason: 400 bad SHA, 404 unknown overlay
  (the message names it) or, if the body is a bare "404 page not found", a
  server or auth proxy that predates `/checkout/` support (report that to the
  user; do not retry), 422 SHA unreachable or archive too large. Fix and rerun.
* Connection refused: the auth proxy is not at `127.0.0.1:9100`; ask the user
  for `MCP_PROXY_URL`. Do not bypass the proxy or supply your own token.
* No shell or no `curl`: call `gitops_checkout` with `"inline": true`. The
  result then has `archiveBase64`; write the files with your own file tools
  only if the archive is small, otherwise report the limitation.
