# CONTEXT (handoff)

Last updated: 2026-12-08, before the public launch.
Project: BackupVouch, a Kubernetes operator in Go (kubebuilder v4) that runs PostgreSQL backups and verifies them by restoring into a scratch Postgres.
Repo: github.com/souvik-biswas-dev/backupvouch, local path `~/oss/backupvouch`. Author: Souvik. Free Claude plan, so work is done in small steps and handed over with this file. Site: https://backupvouch.pages.dev (Cloudflare Pages, uploaded from `site/`).

## Where things stand
- Done and merged: operator, runner, dashboard, docs, LICENSE (Apache-2.0), API domain `backupvouch.pages.dev` (D23), site, monitoring files, release workflow. `v0.1.0` tagged 2026-10-25; images on ghcr.io are public and the cosign signatures verified; `hack/install-test.sh` passed against the public images.
- Real-database testing done 2026-10-25 (`docs/REAL-DB-TEST.md`, results table): demo DB, Chinook, Lego, Pagila (public sample databases) and a synthetic 1 GB database with 4 extensions, 2 custom roles and a 6M-row table (backup 17 s, restore 13 to 26 s). Not production data. Findings are in `docs/KNOWN-LIMITATIONS.md`. PR #22 merged.
- Repository About, topics and website are set. About 5 pull requests were open on 2026-12-08 (probably Dependabot).
- Not verified: that a GitHub **Release** page for `v0.1.0` exists with `install.yaml` attached (the repo showed "1 tag"). Check `https://github.com/souvik-biswas-dev/backupvouch/releases` and `https://github.com/souvik-biswas-dev/backupvouch/releases/download/v0.1.0/install.yaml` in a private window. `docs/INSTALL.md` links to that file.
- Not launched: no post, no video, 2 stars.

## Do now (in this order)
1. Confirm the Release page and the `install.yaml` link work (see above). If not, publish the release (`docs/RELEASE.md` step 6).
2. Clear the open pull requests: merge green Dependabot PRs one at a time (run `make verify` locally for Kubernetes or controller-runtime bumps), close the rest.
3. **v0.1.1: fix the three limitations that hurt trust most** (all in `docs/KNOWN-LIMITATIONS.md`), one chat each, Go code, with `make verify`:
   a. A failed backup still shows the last good verification (`VERIFIED True`). For a tool whose job is to tell the truth about backups, this should be clearer: show the verdict for the newest backup, or add a condition/column for the newest attempt.
   b. Wrong credentials are reported as `SourceUnreachable` / `StorageUnreachable`. Add distinct reasons or at least accurate messages.
   c. Source error messages are cut at 120 characters; the useful part can be lost.
   Then tag `v0.1.1` (`docs/RELEASE.md`, signing included) and update `CHANGELOG.md`.
4. Record the 2 minute demo as a GIF or asciinema recording and put it at the top of the README (`docs/LAUNCH.md`, "The demo").
5. Open the starter issues from `docs/launch-issues.md` (labelled `good first issue` / `help wanted`).
6. Then launch with `docs/LAUNCH.md`: a soft launch first, the public posts after.

## Open items
- `config/manager/manager.yaml` has no `--allowed-runner-images` (D14).
- Prune counts are not read by the controller (documented).
- Dashboard checks nobody has done: 375 px layout, keyboard use of the track, reduced motion.
- Production-readiness plan (do one per chat, in this order): Postgres 14, 15, 17 with a CI matrix; tests for `cmd/runner` (about 31%) and `internal/checks` (about 48%) against a real Postgres; TLS to database and storage and dump encryption (design first); failure tests on a real cluster; Helm chart (`kubebuilder edit --plugins=helm/v2-alpha`, check the plugin name); `v1beta1` API; a security review. Out of scope on purpose: point-in-time recovery and WAL archiving.
- The `pages.dev` name belongs to the Cloudflare account that created it: keep that account. Changing the API group after wider use is a breaking change.

## How to work
1. Upload this file plus the files to change; the assistant edits and returns a zip.
2. Always `git switch main && git pull --ff-only` first, then a new branch, then `unzip -o <zip>`; `git status --short` should list only the zip's files.
3. Before every commit: `make fmt && make verify`, `make dashboard-js-test`, `git status --short config/ api/` (empty unless the PR changes the API), `go mod tidy && git diff --stat go.mod go.sum` (empty), `grep -rIn '^<<<<<<<' . --exclude-dir=.git --exclude-dir=bin` (nothing).
4. `make lint` fails locally with a toolchain mismatch; CI lint is the real one. Lint rules: no `sort` package (use `slices`/`cmp`), `new(expr)` instead of a `ptr` helper, preallocate slices, no variable names that shadow an import.
5. Branch per step, `git commit -s`, PR, wait for Tests, Lint and E2E, merge.
6. The assistant's sandbox has no Go: Go code it writes is only compiled when you run `make verify`.

## Prompt to start the next chat
1. Fix limitation (a): "Read CONTEXT.md and docs/KNOWN-LIMITATIONS.md. Fix limitation (a): a failed backup still shows the last good verification. Show me the current code path first, propose the smallest API change, then give me a zip, tests, and the local commands. I will paste `make verify`."
2. Fix (b) and (c): the same, naming the limitation.
3. Launch: "Read CONTEXT.md and docs/LAUNCH.md. v0.1.1 is released. Help me finalize the Show HN post, the LinkedIn post and the blog post using only facts in the docs. I will paste my demo recording link."
4. Anything else from "Open items": name it.
