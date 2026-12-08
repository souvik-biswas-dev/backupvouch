# Starter issues

Open these on GitHub before the launch, with the labels `good first issue` and/or `help wanted`, so a visitor sees a project that is going somewhere. Each one is small and has a clear end. Edit the wording to match the current code.

## 1. A failed backup still shows the last good verification
**Labels:** bug, help wanted
After a failed backup, `VERIFIED` stays `True` and `status.history` entries for failed backups carry the earlier `verificationResult`. Check `lastBackup` and `BackupReady` as well. Proposal: make the printed verdict refer to the newest attempt, or add a column for the newest backup result. Done when a failed backup shows clearly in `kubectl get backuppolicy` and a controller test covers it. See `docs/KNOWN-LIMITATIONS.md`.

## 2. Wrong credentials are reported as "unreachable"
**Labels:** bug, good first issue
A wrong password or S3 key gives `SourceUnreachable` / `StorageUnreachable` although the server answered. Done when authentication failures have their own reason (or a clear message) and a test covers each.

## 3. Source error messages are cut at 120 characters
**Labels:** bug, good first issue
The useful part of a message (for example `password authentication failed for user ...`) can be cut off. Done when the limit keeps the most useful part, still never includes row data, and has a test.

## 4. Support PostgreSQL 14, 15 and 17 in the runner
**Labels:** enhancement, help wanted
The runner image has the 16 tools. Add a build argument to `Dockerfile.runner`, a CI matrix, and a test that backs up and restores each major version. Done when the demo passes for each version and the docs list them.

## 5. Add tests for `cmd/runner` and `internal/checks`
**Labels:** good first issue, testing
Coverage is about 31% and 48%. Add table-driven tests, and a test against a real Postgres in CI (a service container). Done when coverage goes up and the new tests run in CI.

## 6. Log restore warnings from the verify runner
**Labels:** enhancement, good first issue
The verify runner writes nothing to its log on success, so restore warnings are not recorded. Done when warnings are logged (without row data) and the runbook says where to read them.

## 7. A Helm chart
**Labels:** enhancement, help wanted
Generate or write a chart (for example `kubebuilder edit --plugins=helm/v2-alpha`), document it in `docs/INSTALL.md`, and test it in `hack/install-test.sh`. Needed for Artifact Hub.

## 8. Dashboard accessibility pass
**Labels:** good first issue, dashboard
Check the 375 px layout, keyboard use of the track (arrows, Home, End, Enter) and `prefers-reduced-motion`; fix what is wrong. Done when each is checked and any bug is fixed with a JS test where possible.
