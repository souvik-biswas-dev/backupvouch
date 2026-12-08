# Launch plan

Everything you claim must be something you ran or something written in this repository's docs. Never say "production ready". Never state facts about other tools that you did not check (the table in `docs/SPEC.md` has the date it was checked).

## What you have to say (the facts, all in the repo)

- A backup job that exits 0 proves little. BackupVouch restores every backup into a throwaway Postgres, runs your SQL checks, and reports the result in status, events, Prometheus metrics and a read-only dashboard.
- The sabotage demo: the stored dump is overwritten after the backup job succeeded, and BackupVouch rejects it with `ChecksumMismatch`.
- Tested on a kind cluster: the demo database, three public sample databases (Chinook, Lego, Pagila) and a synthetic 1 GB database with 4 extensions, 2 custom roles and a 6M-row table (1006 MB source, 158 MB dump, backup 17 s, restore 13 to 26 s). Signed images, SBOM, a clean-install test.
- Honest limits (say them first, they build trust): PostgreSQL 16 only; plain dumps to S3; no point-in-time recovery; the restore uses `--no-owner --no-privileges`, so a pass proves data, schemas, extensions, indexes and large objects, not roles or grants; not tested on production data. See `docs/KNOWN-LIMITATIONS.md`.

## Before the public launch (this is what makes it look professional)

- [ ] GitHub Release page for `v0.1.0` exists, `install.yaml` downloads. Then `v0.1.1` with the three trust fixes from `docs/CONTEXT.md` (a failed backup showing `VERIFIED True` is the one a reader will notice first).
- [ ] The README top shows the demo as a GIF or recording, then the quickstart. A reader decides in ten seconds.
- [ ] Social preview image uploaded (Settings, Social preview: `assets/brand/social-preview.png`), About text, topics (done).
- [ ] No red CI, no old Dependabot pull requests lying around.
- [ ] 5 or 6 starter issues open and labelled (`docs/launch-issues.md`): people join projects that have a visible next step.
- [ ] You have a free week after the launch to answer within hours, not days.

## The demo

Record the terminal, about 2 minutes, readable font size, no music, no sped-up important parts.

1. (0:00) One sentence: "A backup only counts once it has been restored and checked."
2. (0:15) The `BackupPolicy`: schedule, source, bucket, two SQL checks.
3. (0:30) `kubectl get backuppolicy -w`: backup, restore, `VERIFIED True`, restore time.
4. (1:00) Bit rot: overwrite the stored dump, re-verify with the annotation. `VERIFIED False`, `ChecksumMismatch`, the event, the metric at 0.
5. (1:40) The dashboard saying it in plain words.
6. (1:55) Repo and site, "early alpha, feedback wanted".

Tools: `asciinema rec` (then convert with `agg` to a GIF for the README), or the screen recorder of your desktop plus a short upload to YouTube. Put the recording at the top of the README and in the release notes.

## Free promotion, in order

**Week 0: soft launch (5 to 10 people, no public post).** Send the repo to people who run Postgres on Kubernetes (colleagues, friends, people you met through your upstream contributions) with one question: "Would you run this against a staging database? What would stop you?" Fix what they say before the public post. Ask them to open issues, not to star.

**Week 1: public launch, one channel per day, so you can answer everything.**
1. **Show HN** (Hacker News). Rules: something people can try without signing up, honest title, no asking for votes. Best on a weekday morning US time, which is evening in India (about 18:30 to 20:30 IST on Tuesday to Thursday). Stay online for several hours to reply to every comment. Draft below.
2. **LinkedIn** post with the demo recording. This is your strongest channel for visibility to hiring managers and the platform-engineering community; also add the project to your profile's Featured section and your CV (draft below).
3. **Reddit**: r/kubernetes, r/PostgreSQL, r/devops, r/golang. Read each subreddit's self-promotion rules first, some only allow it in a weekly thread or with a text post. Lead with the problem and the sabotage story, put the link last, and answer every comment. Do not post the same text to all of them on the same day.
4. **Blog post** on dev.to or Hashnode (free, and they syndicate well): "My backup job said success. The backup was garbage." Outline below. Post it on your own site too (`site/`).
5. **Fediverse, Bluesky, X**: a short post with the recording and the hashtags #kubernetes #postgresql #golang #sre.

**Weeks 2 to 4: be found, not loud.**
- Newsletters accept submissions: Postgres Weekly and Golang Weekly (Cooperpress), the CNCF's KubeWeekly, DevOps Weekly. Check each site for the current way to submit; send one short paragraph and a link.
- "Awesome" lists on GitHub: search for awesome kubernetes, awesome operators and awesome postgres lists, read their contribution rules, and open a pull request only where the project fits. Do not submit to awesome-go yet; it expects more maturity.
- Kubernetes and CNCF Slack: use the channels for questions and feedback, not for advertising. A good question ("how do others verify backups?") with a link at the end is accepted more often than an announcement. Read the channel rules.
- Meetups and conferences: a 5 minute lightning talk at a local Kubernetes or Postgres meetup, or a CNCF community call that takes demos. Talks are the best free marketing for an operator.
- Operator and package catalogs: Artifact Hub and OperatorHub.io need a Helm chart or an OLM bundle. That is a later step after the Helm chart exists.
- Open a friendly issue or discussion with FireDrill's maintainer about the two approaches. It is honest, it is how the space grows, and it may send you users.

**Keep going:** one small release every one or two weeks with a CHANGELOG line for each real user report. Answer every issue within a day or two. The first three people who run it on a real database and tell you what broke are worth more than 300 stars.

## What to measure

- Issues and discussions from people who ran it on a real database (the real signal).
- GitHub Insights: Traffic (visitors, clones, referrers) and Community.
- Stars, forks, and who they are, last.
- Use the referrers to see which channel worked, and repeat that one.

## Drafts (edit them, keep them honest)

**Show HN title:** `Show HN: BackupVouch, a Kubernetes operator that restores your Postgres backups to prove them`

**Show HN first comment:**

> A backup job that exits 0 proves very little: a truncated dump, a rotated credential or a missing table usually shows up during an incident. BackupVouch takes a PostgreSQL backup on a schedule, restores it into a throwaway Postgres, runs SQL checks you wrote, and reports the result in status conditions, events and Prometheus metrics.
>
> In the demo I overwrite the stored dump after the backup job succeeded, and it is rejected with a checksum mismatch.
>
> It is an early alpha. PostgreSQL 16 only, plain dumps to S3, no point-in-time recovery. I tested it in kind with three public sample databases and a synthetic 1 GB database (backup 17 s, restore 13 to 26 s). The restore uses `--no-owner --no-privileges`, so a pass proves data, schemas, extensions and indexes, not roles or grants. Not tested on production data. FireDrill already verifies backups made by other tools; this is a smaller operator that takes the backup and checks it in one resource.
>
> I would like to hear what breaks on your database. Repo: https://github.com/souvik-biswas-dev/backupvouch  Site: https://backupvouch.pages.dev

**LinkedIn:**

> I built an open-source Kubernetes operator that answers one question: would last night's database backup actually restore?
>
> Most teams find out a backup is broken during an outage. A backup job that exits 0 proves very little.
>
> BackupVouch (Go, kubebuilder) takes a PostgreSQL backup, restores it into a throwaway database, runs SQL checks you wrote, and reports the result in status, events and Prometheus metrics. In the demo I corrupt the stored file after the backup succeeded, and it catches it.
>
> What I learned building it: [one or two real lessons, for example: a failed backup can still show an old verification, so the status has to name the newest attempt; or what the 1 GB restore taught you].
>
> It is an early alpha (Postgres 16, S3, kind-tested). I am looking for people who will try it on a staging database and tell me what breaks.
>
> Demo and repo: https://backupvouch.pages.dev
> #kubernetes #postgresql #golang #sre #opensource

**Blog post outline: "My backup job said success. The backup was garbage."**
1. The story: the job exits 0, the file is bad. What exit codes cannot tell you.
2. What a restore check is: restore into a scratch database, run questions against it.
3. Show the sabotage and the `ChecksumMismatch` result (real output from `docs/TESTING.md`).
4. Design choices with reasons: logical dumps, a scratch Postgres per run, SQL checks, short failure messages that never carry row data (`docs/DECISIONS.md`).
5. What the 1 GB database showed (the numbers) and what the sample databases found (`docs/KNOWN-LIMITATIONS.md`).
6. What it does not do, and when to use CloudNativePG, pgBackRest, Barman or FireDrill instead.
7. Try it: `make demo`, the repo, how to give feedback.

## Answers to the questions you will get

- **Why not CloudNativePG, pgBackRest or Barman?** They are good at physical backups and point-in-time recovery, which BackupVouch does not do. BackupVouch verifies plain dumps. Verifying their backups is a possible later step, not a promise.
- **Why not a CronJob with a script?** You can. BackupVouch gives you the restore into a scratch database, retention, the status conditions, events, metrics, checksum checks, and an operator that recovers from restarts, so you do not maintain the script.
- **Is it safe for my data?** It reads from the source with the credentials you give it, writes dumps to your bucket, and restores only into a scratch Postgres it creates and deletes. It never restores into your database. Failure messages avoid row data (a failed boolean or short number check can show the value, see `docs/ARCHITECTURE.md`). See `SECURITY.md`.
- **What does a pass prove?** That the stored file matches its checksum, restores, and your SQL checks pass on the restored copy. Not roles, ownership or grants.
- **How does it compare to FireDrill?** FireDrill verifies backups made by other tools and has more verification features (signed evidence, RTO and RPO targets); it does not take backups. BackupVouch takes the PostgreSQL backup and verifies it in one resource.
- **Production ready?** No. Alpha, API `v1alpha1`, see the limits above.
