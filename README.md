# Valystrum for GitLab CI/CD

GitLab CI/CD templates: scan each merge request with Valystrum for leaked secrets, code weaknesses (SAST) and IaC misconfiguration, and upload a CycloneDX SBOM.

Two GitLab CI/CD components:

- **`security-scan`** scans each merge request for **leaked secrets**, **code weaknesses (SAST)** and **IaC
  misconfiguration** (Terraform, CloudFormation, Azure Resource Manager templates, Kubernetes, Helm, Dockerfile),
  shows the findings in the merge request's Code Quality widget, and fails the job on a critical or high finding.
- **`sbom`** makes a **CycloneDX** bill of materials with the official CycloneDX generators and uploads it to your
  Valystrum software inventory, where its components are matched against CVE feeds and your licence policy.

Both are part of the Gold plan and above. This project is licensed under the Apache License 2.0 ([LICENSE](LICENSE));
the Valystrum platform it calls is not. The GitHub equivalents are `valystrum/valystrum-pipeline` and
`valystrum/valystrum-sbom`; the request, the signature, the retries and the scan's failure rule are the same. Releases
are listed in [CHANGELOG.md](CHANGELOG.md).

> **Status, 2026-11-20.** Written for Valystrum v0.22.0 and later (app.valystrum.io has run it since 2026-10-30), and
> for the changes of 2.0.0 listed in [CHANGELOG.md](CHANGELOG.md), which need
> it. So far these components have run only under `gitlab-ci-local`, not on a GitLab instance: the first customer
> pipeline is their first real run.


## Quick start

```yaml
include:
  - remote: https://raw.githubusercontent.com/valystrum/valystrum-gitlab-ci/2.0.0/templates/security-scan.yml
    inputs:
      url: https://app.valystrum.io/api/v1/<org>/pipeline/scan
  - remote: https://raw.githubusercontent.com/valystrum/valystrum-gitlab-ci/2.0.0/templates/sbom.yml
    inputs:
      url: https://app.valystrum.io/api/v1/<org>/sbom/ingest
      complete: true

valystrum-sbom:
  before_script:
    - npm ci --ignore-scripts --no-audit --no-fund
```

This project's source is on GitHub, at github.com/valystrum/valystrum-gitlab-ci, so the templates are included by
URL, pinned to a release tag. Your GitLab fetches each file when it creates a pipeline, so it must be able to reach
raw.githubusercontent.com. To pin the files' content as well, add `integrity: sha256-<base64 SHA-256 of the file>`
under each `remote:` (GitLab 17.9 and later). To include them as CI/CD components, from the project's mirror on
GitLab.com or from a copy on your own GitLab, see [As a CI/CD component](#as-a-cicd-component).

This README describes 2.0.0; what 1.0.0 does differently is under [Updating](#updating).

[`examples/.gitlab-ci.yml`](examples/.gitlab-ci.yml) is a complete pipeline to copy, with the `workflow:` rules and the
`stages:` list that step 3 explains. Its `include:` is the quick start's.

## Setup, from the key to the first green pipeline

**Requirements.** GitLab 17.0 or later (the templates take `inputs:`, and the component form needs CI/CD components,
generally available from 17.0) and, for step 2's **Masked and hidden** visibility, GitLab 17.4 or later. A Linux
runner whose executor runs the job's `image` (Docker or Kubernetes); on a shell executor the machine itself needs
bash, git, curl and openssl, and jq unless it is x86_64 or aarch64 and can reach github.com. Each job writes its script
to a file of its own under `TMPDIR` (`/tmp` by default), runs it and removes it, so jobs that run at once on one machine
do not meet. Besides your Valystrum URL, the jobs reach github.com when their image has no jq (see the scan's `image`
input), and the SBOM job reaches the package sources of each generator it runs: your npm registry, PyPI (or the index
pip is configured with), the Go module proxy and sum.golang.org, or your Maven repositories.

**1. Issue the project's CI key in Valystrum.** An organisation owner or admin opens **Settings, CI pipeline keys**
and issues a key for the project's full path exactly as GitLab names it in `CI_PROJECT_PATH`, for example
`acme/platform/web-api` (nested groups included, case included). The secret (`cs_wh_...`) is shown once. The same key
signs the scan and the SBOM upload. Each project takes one of the plan's repository slots; rotating a live key does
not, but issuing a revoked key again does. At the plan's repository allowance, issuing a key for another project, or
again for a revoked one, is refused with HTTP 409 `QuotaExceeded` and a message naming the limit, until you revoke a
key or add repositories. Every key names one project: there is no organisation-wide key, so a project without a key of
its own is refused with HTTP 401 `Invalid signature: sign with this repository's CI key`, on the scan and on the SBOM
upload alike. Over the API, from a signed-in admin session:

```bash
curl -X POST https://app.valystrum.io/api/v1/<org>/pipeline/config \
  -H "content-type: application/json" -H "cookie: <your signed-in session cookie>" \
  -d '{"repo": "acme/platform/web-api"}'
```

**2. Store the secret as a CI/CD variable** (project **Settings, CI/CD, Variables**) named `CS_WEBHOOK_SECRET`, with
**Masked and hidden** visibility. Leave **Protect variable** off: a protected variable reaches only pipelines of
protected branches, so a merge request from a feature branch would get none and its scan job would fail with
`VALYSTRUM_SECRET is empty`. Anyone who can run a pipeline in the project can use the key. It signs only this
project's scans, its SBOM uploads and two small calls the scan job makes beside the scan: one tells Valystrum that a
branch of this project is gone (never the default branch), so that branch stops holding its findings, and one asks
for the commit of a branch's last scan. It reads back only what those calls answer: a scan's id, verdict, findings
and the checks that ran, with a blast radius taken from your Valystrum inventory (whether a cloud resource whose
name or provider id, or else an asset whose name, contains the resource the most severe IaC finding names, how many
direct relations it has, and the failing automated controls linked to it, counted and named by their codes, up to
five), an upload's counts with whether its components were linked to an asset, the commit Valystrum last scanned on a
branch, and how many findings a branch whose merge request ended had held. No id of a record in your inventory comes
back. The jobs also take a variable named `VALYSTRUM_SECRET` if you prefer that name.

**Rotating and revoking the key.** Issuing a key again for the same project in **Settings, CI pipeline keys** rotates
its secret. The old secret stops working at once, so update `CS_WEBHOOK_SECRET` straight away. Until you do, the scan
job fails (with `fail-on-error: false` it passes, with an error line in its log) and the SBOM job fails with HTTP 401
`Invalid signature`. Over the API, a second `POST .../pipeline/config` for the same project leaves a live key's
secret alone (a revoked one's is issued anew) unless the body carries `"regenerateSecret": true`. The same page
revokes a key (`DELETE /api/v1/<org>/pipeline/config/<keyId>`), which returns its repository slot. Gold includes 100
repositories and Enterprise a custom number. From Gold, 25 more are an add-on, priced on the [price list](https://valystrum.com/pricing). A
rotation also starts the project's scan and SBOM order again (see [What it compares, and the branch](#what-it-compares-and-the-branch)).

**Optional: the merge request comment.** To have the findings posted as one comment on the merge request, updated on
every push, create a project access token (**Settings, Access tokens**) with the Reporter role and the `api` scope, and
store it as a CI/CD variable named `VALYSTRUM_GITLAB_TOKEN`, **Masked and hidden** and, as for the secret, not
protected. On GitLab.com, project access tokens need the Premium or Ultimate tier; on the Free tier, a personal access
token with the `api` scope works the same way, best from a user made for it with the Reporter role in the project, and
the comment is then posted under that user's name. The job passes the token to Valystrum with each merge request's
scan, which uses it for that scan's comment and never stores it. Without it the findings show in the job's log, its
Code Quality report and Valystrum.

Valystrum posts the comment itself, from its own servers, through your GitLab's API (`CI_API_V4_URL`). That address
must be https, at a public address Valystrum can reach, with a certificate from a public certificate authority: a
GitLab on a private network, or served over plain http, gets no comment, and the scan is not affected. A comment
Valystrum could not post (a token without the right, one past the expiry date GitLab gave it, at most a year ahead by
default, or an API it cannot reach) leaves no line in the job's log and changes nothing in the scan, so if no comment
appears, check the token and the address.

**3. Include the components** as in the quick start, with `<org>` replaced by your organisation's slug.
**Settings, CI pipeline keys** shows the scan's URL; the SBOM's is the same with `sbom/ingest` in place of
`pipeline/scan`. Pin a release tag (the `2.0.0` in each URL, or `@2.0.0` on a component), not a branch, so a new
release reaches your pipelines only when you move the pin.

The scan job runs in merge request pipelines, so the project must create them. If your `.gitlab-ci.yml` has
`workflow: rules`, they must let `merge_request_event` pipelines through, or the scan never runs on a merge request
and nothing fails to tell you. Without any workflow rules, a push to a branch with an open merge request starts both a
branch pipeline and a merge request pipeline; the `workflow:` block in
[`examples/.gitlab-ci.yml`](examples/.gitlab-ci.yml) starts one or the other, never both. Every job the components add
runs in the `test` stage unless you set `stage`, and a `stages:` list of your own must contain that stage.

GitLab adds a job to a merge request pipeline only when the job's own `rules` (or `only`) let `merge_request_event`
in; a job without them runs in branch and tag pipelines alone. With the example's `workflow:`, a branch with an open
merge request gets no branch pipeline, so your own jobs that have no `rules` stop running for it: give them rules as
well, for example `- if: $CI_PIPELINE_SOURCE == "merge_request_event"` and `- if: $CI_COMMIT_BRANCH`. The example's
`workflow:` also starts no pipeline for a tag: add `- if: $CI_COMMIT_TAG` to it if you build or release from tags.

**4. Make the scan a merge gate.** In **Settings, Merge requests**, turn on **Pipelines must succeed**. The scan job
fails on a critical or high finding; only that setting stops the merge.

**5. Open a merge request.** The `valystrum-security-scan` job runs in the merge request pipeline and on the default
branch, and `valystrum-sbom` runs on the default branch. A green first run reads `Scan complete: 0 finding(s),
passed=true.` and `Ingested N components into Valystrum as source 'acme/platform/web-api'; removed 0 it no longer
lists.` The scan then shows in Valystrum's **Dev Pipeline** module, its findings in **Findings**, and the components
under **SBOM & Licences**. **Settings, CI pipeline keys** shows when each key was last used: a key still marked never
used after the jobs ran means their requests named another path or another organisation's slug in the URL (see HTTP
401 `Invalid signature` under [Troubleshooting](#troubleshooting)), or never reached the key (an error before the
request, an HTTP 413 or 429, or no answer, in the job's log). A key is marked used before its signature is checked, so
a wrong secret marks it too.

### As a CI/CD component

GitLab includes a CI/CD component (`include: component`) only from a project on the same instance, and this project's
source is on GitHub. On GitLab.com, its mirror gitlab.com/valystrum/valystrum-gitlab-ci carries the same release tags
and is its home in the CI/CD Catalog: include the templates as components by their path,
`gitlab.com/valystrum/valystrum-gitlab-ci/security-scan@2.0.0` and `gitlab.com/valystrum/valystrum-gitlab-ci/sbom@2.0.0`,
with the same `inputs:` as in the quick start.

On a self-managed GitLab, or when your GitLab cannot reach raw.githubusercontent.com, copy or mirror this project into
a group on your GitLab and include it from your copy, pinned to a release tag: as a component by its path
(`$CI_SERVER_FQDN/<your group>/valystrum-gitlab-ci/security-scan@2.0.0` and `.../sbom@2.0.0`), or by project
(`include: project: <your group>/valystrum-gitlab-ci`, `ref: 2.0.0`, `file: templates/security-scan.yml`), with the
same `inputs:` as in the quick start.

The project's own `.gitlab-ci.yml` runs only for a tag: it makes a GitLab release from that tag's section of
CHANGELOG.md, with the GitLab CLI image from registry.gitlab.com, so in your copy it needs a runner that can pull that
image. That release is what lists the components in your instance's CI/CD Catalog, once you mark the copy as a Catalog
project, as it does for the GitLab.com mirror. Included by path and tag, as above, they need no release.

## The security scan

### What it checks

| Check | Engine | Covers |
|---|---|---|
| Code analysis (SAST) | Opengrep over a licence-clean rule pack (GitLab's MIT, Apache-2.0 and LGPL-3.0 rules) | JavaScript and TypeScript, Python, Java, Go, C#, Scala, Kotlin, Swift, Objective-C |
| IaC | Trivy's embedded misconfiguration checks, medium and above | Terraform, CloudFormation, Azure Resource Manager templates (JSON), Kubernetes, Helm, Dockerfile |
| Secrets | Valystrum's secret scanner, over the lines the change adds | AWS keys, GitHub and Slack tokens, Stripe live keys, private keys, Google API keys, Azure storage, Service Bus and SAS keys, Azure DevOps tokens, JWTs, generic API keys |

Ruby, PHP and C are not analysed: the licence-clean rule pack Valystrum uses has no rules for Ruby or PHP, and its C
rules are under a licence Valystrum does not ship.

Code analysis and the IaC checks read each changed file whole, so a critical or high weakness already in a file the
merge request touches fails the job too, even on a line the change did not touch. Secrets are looked for only in the
lines the change adds, so a secret already in the file is not reported. The secret scan skips lockfiles,
`node_modules/`, `vendor/`, `dist/`, `build/`, `out/`, `coverage/` and `.next/`, minified, `.snap` and `.map` files,
and `*.example`, `*.sample`, `*.template` and `*.dist` files, and it ignores values that read as placeholders
(`example`, `xxxx`, `placeholder`, `changeme`, `your_key`, `dummy`, `redacted`, `<...>`). AWS access keys, GitHub
tokens, Stripe live keys, private keys, Azure storage account keys, Azure Service Bus and Event Hubs shared access
keys and Azure DevOps personal access tokens are critical, and Google API keys, Slack tokens and Azure SAS tokens are
high. JWTs and generic API keys are medium, so they are reported but do not fail the job. The two engines run side by
side with 20 seconds each, and the platform waits 25 seconds, so a large change set, or a scan that waits behind two
others the platform is already running, can come back as `timeout`.

Trivy checks a Terraform module as a whole, so a change to one `.tf` or `.tf.json` file also sends every other
Terraform file in its directory (`*.tf`, `*.tf.json`, `*.tfvars` and `*.tfvars.json`, not its subdirectories), after
the changed files and within the same caps, with the list of them. Valystrum counts a Terraform file as read only when
every file on its directory's list arrived: a module read in part can miss a finding that is still there.

Code analysis severities map from Opengrep's to Valystrum's four: ERROR is high, WARNING (and a rule's MEDIUM) is
medium, INFO is low, and a rule tagged with a directly exploitable weakness (CWE-78, 89, 94, 95, 502, 798 or 918:
command, SQL, code and eval injection, unsafe deserialization, hardcoded credentials, SSRF) is raised to critical. An
IaC finding keeps Trivy's severity. So an ERROR rule's finding fails the job, and a WARNING rule's is reported only,
unless its weakness is one of those raised to critical.

### Scan inputs

| Input | Default | What it does |
|---|---|---|
| `url` | required | `https://app.valystrum.io/api/v1/<org>/pipeline/scan` |
| `repo` | `$CI_PROJECT_PATH` | The project as its CI key names it. It picks the key, so it must match exactly |
| `paths` | empty | Space-separated pathspecs that narrow the diff, and so the secret scan (`infra/ app/`). A file renamed or moved into or out of them is kept with both its paths. The files sent for code analysis are every changed file all the same |
| `send-file-contents` | `true` | Send the changed files, which code analysis and the IaC checks need. Off, only secrets are scanned |
| `fail-on-findings` | `true` | Fail the job on a critical or high finding. Off, the job only reports |
| `fail-on-error` | `true` | Fail the job when the scan could not run (no jq, no answer, a refusal such as a wrong secret or HTTP 413 over 2 MB), the platform could not complete it, its code and IaC scanner did not finish the files sent, or Valystrum could not read every line of the change for secrets (a file of the diff it could not read, a binary file read only in part or not at all): nothing, or not everything, was checked. Off, such a job passes with a warning, which accepts that a change nobody checked goes through |
| `stage` | `test` | The stage the job runs in, and the two branch jobs below with it |
| `image` | `buildpack-deps:trixie-scm` by digest | The image of the job and of the two branch jobs: it needs bash, git, curl and openssl. The default has no jq, so the job fetches jq 1.8.2 from github.com on every run and checks it against its SHA-256 (x86_64 and aarch64 only); a runner that cannot reach github.com needs an image with jq. Pin your own by digest too |

To change anything else (rules, `needs`, `tags`, `allow_failure`), define a job named `valystrum-security-scan` in your
`.gitlab-ci.yml`: GitLab merges its keys over the component's. Keywords under your pipeline's `default:` (a
`before_script`, `after_script`, `cache`, `services`, `tags`) apply to every job the components add too. If your
default `before_script` needs a toolchain the scan's image lacks, or your checkout (the two branch jobs below have
none), give `valystrum-security-scan`, `valystrum-branch` and `valystrum-branch-deleted` their own `before_script: []`,
or `inherit: default: false`: a `valystrum-branch` that fails fails the merge request pipeline.

The `security-scan` component also adds two small jobs to merge request pipelines, `valystrum-branch` and
`valystrum-branch-deleted`, which tell Valystrum when the merge request ends (see the next section). They use a GitLab
environment per merge request, `valystrum/mr-<number>`, of the tier `other`. `valystrum-branch` runs at once (it only
opens the environment), and `valystrum-branch-deleted` waits as a manual job that is allowed to fail, so it never holds
the pipeline or the merge; GitLab runs it when the merge request is merged or closed. Do not run it by hand, or stop
the environment, while the merge request is open: Valystrum then takes the branch as gone, and the default branch's
next scan can resolve what only that branch carried, until a later scan of the branch finds it again. To leave both
jobs out, give both `rules: [{ when: never }]` in your `.gitlab-ci.yml`.

### What it compares, and the branch

In a merge request pipeline the job diffs the source branch against the commit it shares with the target branch
(`CI_MERGE_REQUEST_DIFF_BASE_SHA`), and sends the source branch (`CI_MERGE_REQUEST_SOURCE_BRANCH_NAME`) and the merge
request's number (`CI_MERGE_REQUEST_IID`). On a push to the default branch it diffs against the commit before the
push. It also sends the pipeline's id (`CI_PIPELINE_ID`), the project's default branch (`CI_DEFAULT_BRANCH`) and the
commit's time: Valystrum orders a branch's scans by the pipeline id, and a scan of the default branch decides a
finding once it has read the file. A shallow clone (GitLab's default depth is 20) is deepened first, so the diff has
its base. A merge request from a fork, run in the parent project, sends the fork's branch as `<fork path>:<branch>`,
a name no branch of your project can have (git refuses a colon in a branch name), so a fork's `main` never counts as
your default branch, and two forks' branches of one name are two branches.

A pipeline that names no commit before it (the first push of a branch, a scheduled or manually run pipeline) is
compared with the commit of the branch that Valystrum last scanned, when the pipeline's commit descends from it, so
every commit since is read; otherwise, with the previous commit. Rotating the project's key, or rebinding it to a new
path, starts the order of its scans and of its complete SBOM uploads again: the pipeline ids already recorded are set
aside, the next scans are ordered against them by the commit's time, and the
next complete SBOM upload is taken whatever its id.

In a merged results pipeline (GitLab Premium and Ultimate), the job runs on the merge of the source branch into the
target branch, so the files it reads are the merged result. The commit it sends is the source branch's head
(`CI_MERGE_REQUEST_SOURCE_BRANCH_SHA`).

Each scan that reads a file in full is its branch's read of it. Once the default branch has read a file, its scans
decide that file's findings: a fix closes a finding when it reaches the default branch, and a merge request or an old
branch that still carries the finding neither reopens nor holds it. Until the default branch has read the file, every
branch that read it holds the finding while its latest scan still finds it, so a fix on a merge request closes a
finding only when the default branch has not read that file and no other branch still finds it. Scanning the default
branch as well (the component does) is how it reads the code. A pipeline that finishes after a newer one of the same
branch cannot reopen what the newer scan closed, and a retried job keeps its pipeline's id.

A scan closes a finding only when it reads the finding's file and no longer finds it there. A code or IaC finding
needs a file the code and IaC scanner read to the end: with `send-file-contents: false`, for a file over the size caps
or a binary file, or when that scanner timed out or failed, the file is not read and nothing in it closes. A secret
needs the whole file sent, which Valystrum reads again in full (the scan itself reads only the added lines); a file the
secret scan skips, such as a lockfile, is never read for secrets. A file the change deletes is read for every kind. A
closed finding is resolved with a dated note (`Fixed: not found by the code scan of 28 Oct 2026`), its open
remediation items move to ready for verification, for a person to verify and close, and a linked Jira or ServiceNow
ticket gets the note as a comment. A finding a person reopened stays open until a scan finds it again, and only a later
scan that no longer finds it closes it. A resolved finding that a scan finds again reopens, and its items waiting for
verification go back to in progress, with a comment on their ticket.

Three more cases prove no fix. A Terraform file needs its whole directory sent (see [What it checks](#what-it-checks)).
A file where the scan reports a leaked secret is not read for code and IaC findings, since a finding on the secret's
own line is reported once, as the secret. And a finding whose rule the scan no longer runs (Valystrum moved its rule
pack, a scanner's version or the IaC severity floor, and that rule did not run) is not taken for fixed: a critical or
high one stays open with the note `No longer checked by the code scan of 28 Oct 2026: the check that raised it was
retired. Confirm it is fixed, then close it`, and a lower one is resolved with `Resolved by the code scan of 28 Oct
2026: no longer checked, as the scan's rules changed and no longer run the rule that raised it`.

A leaked secret is never closed by a scan: taking it out of the code does not close its finding, since whoever copied
it still has it. Once the deciding scan no longer sees it, the finding stays open with the note `No longer visible to
the code scan of 28 Oct 2026: confirm you rotated it, then close it`, its open remediation items move to ready for
verification as a fixed finding's do, and you then close it yourself. A file the change deletes closes its other
findings by the same branch rule as a fix. A finding someone marked accepted risk or a false positive keeps that
verdict.

GitLab runs no pipeline when a branch is deleted, but it stops a merge request's environment when the merge request is
merged or closed, and that runs `valystrum-branch-deleted`, which tells Valystrum the source branch is gone (a fork's
under its `<fork path>:<branch>` name) and scans nothing. The branch then holds none of its findings, and a scan of it
still running, of a commit made before, changes nothing. A finding no other branch holds is resolved by the default
branch's first scan after that, noted `Resolved by the code scan of <day>: no branch holds it any more, since the
branch that carried it was deleted` (a secret instead asks you to confirm its rotation). The default branch's own
scan of a merge comes first, so what a merged branch brought is read there before anything is resolved. A branch
deleted without a merge request, or one whose pipelines leave out the two jobs, tells Valystrum nothing: what only it
carried stays open until a scan of the default branch reads the file without it, or until you close it in
**Findings**. The Secrets inventory's rows from CI stay as they are: a secret pushed to a branch was pushed. A finding
found only by scans that named no branch (a tag pipeline your own `rules` added), or last found before Valystrum
v0.21.0, has no branch on record: it too closes only when a scan of the default branch reads its file without it, or
when you close it in **Findings**.

A file the change renames or moves takes its findings to its new path, and if that move fails, the project's next scan
finishes it. Git has to report the change as a rename (the `rename from` and `rename to` lines of the diff): the job
asks git for renames over the whole change, before `paths` narrows it, and counts a file as renamed when at least 30%
of it is kept, so a file moved into or out of your `paths`, or moved and largely rewritten, keeps its findings. A file
edited so much that less than 30% of it is kept reads as a deletion and a new file: the new path's findings are raised
afresh, and the old path's close as a deleted file's. A path with any character in it, a non-ASCII one or a double
quote included, is read as it is. Only a scan of a branch that decides the finding moves it, so once the default
branch has read the old file, a merge request that renames it moves nothing and raises what it still finds under the
new path as new findings; when the change reaches the default branch, the old path's open findings close as fixed
although the code only moved.
A finding is not moved onto a path that already has a finding of the same rule. A finding you accepted or marked a
false positive moves with its verdict; where a file's findings do not move, the verdict stays on the old path.

### What blocks a merge, and what does not

The job fails when the scan reports any **critical or high** finding (with `fail-on-findings: true`). It also fails
when the scan did not run or did not finish, since a change nobody checked must not pass as one that was checked:
when the job has no jq and cannot fetch one, when the scan endpoint cannot be reached, times out, answers a 5xx after
three attempts or refuses the request (HTTP 413 over 2 MB included), when the platform answers that it could not
complete the scan, when its answer is not one JSON object carrying a verdict (a proxy's page, a body without a boolean
`passed` and a list of `findings`, one that lists `errors`), when its code and IaC scanner answered anything but `ok`
for the files sent, when the changed files took the request over 2 MB and went without their contents, so no code
or IaC check ran, or when Valystrum could not read every line of the change for secrets (a file of the diff it could
not read, or a binary file read only in part or not at all). The error says what happened, that nothing (or not everything) was checked, and how to opt out.
`fail-on-error: false` is that opt-out: each of these then passes with a warning that says what did not run, and you
accept that a change nobody checked, an outage of Valystrum's or a request over 2 MB, goes through.

**A file left out on its own is not analysed, and does not fail the job.** Files over the caps (see
[What is sent, and what never is](#what-is-sent-and-what-never-is): over 512,000 bytes, past the 300th, past about
1.5 MB of contents) are not sent, so their code and IaC are not analysed (their diff is still read for secrets). The
log warns and `summary.md` names each one (20 at most, then a count), and the job passes on what was checked. A file
is measured as it is sent, in UTF-8: each byte of another encoding counts three.

A scan whose code scanner was busy or timed out (it serves every organisation from two slots) goes again, whole, at
most three tries 15 to 25 seconds apart, each a scan of its own in Valystrum; a timeout on the third fails the job as
above. So does a clone whose history is cut off, when the job cannot deepen it and no diff shows the change: set
`GIT_DEPTH: 0` (or a depth that reaches the merge request's base). A project's first commit passes with nothing to
scan, and a branch's first push is compared with where it leaves the default branch. A change of documents only passes
only when the code scanner answers `ok`, as any other change.

A finding someone decided on in Valystrum does not block. One marked accepted risk or false positive there is
still reported and no longer fails the job; resolving one does not count (a scan that finds it again reopens it, and
it blocks). A `nosemgrep` comment in code, or `trivy:ignore:<check>` in an infrastructure file, silences a finding
too, on the record: the scan still reports it, it does not fail the job, and Valystrum records it as an accepted risk
naming the file, line and commit, so its register shows who silenced what. Take the comment out and the next scan
fails on it again.

The job's log, `summary.md`, the Code Quality report and the merge request comment list a finding taken off the gate
like any other, with its own severity and no mark (a critical one shows as a blocker in the Code Quality widget), and
`VALYSTRUM_FINDINGS` counts it. So a job that passed can still list critical or high findings. For a passed scan that
holds any, the scan's page in Valystrum's **Dev Pipeline** module says how many critical and high findings were taken
off the gate, suppressed inline or accepted in the register.

### Where the findings show

- The merge request's **Code Quality** widget, from the `codequality` report (critical as blocker, high as critical,
  medium as major, low as minor). Inline annotations in the diff need a GitLab tier that has them. GitLab's widget
  compares the merge request's report with the target branch's latest one and lists only the difference (findings
  are matched by rule, file and line). Each scan's report covers only its own change, so the widget can list a
  finding of the default branch's last push as fixed, and leaves out one the target branch's report already had. The
  job log and `summary.md` list all of the scan's findings.
- The job log: a summary table of the 20 most severe findings and one line for every finding
  (`CRITICAL SECRET-aws_access_key deploy.env:1 ...`).
- `valystrum-reports/` as a job artifact, kept for 30 days, failed runs included (`summary.md` with the 20 most severe
  findings, the Code Quality report), and the variables `VALYSTRUM_PASSED`, `VALYSTRUM_FINDINGS`, `VALYSTRUM_SCAN_ID`
  and `VALYSTRUM_CHECKED` for later jobs (a `dotenv` report). When the scan did not run or did not finish,
  `VALYSTRUM_CHECKED` and `VALYSTRUM_PASSED` read `false`, whatever `fail-on-error` says, and `VALYSTRUM_FINDINGS`
  `0` (`VALYSTRUM_SCAN_ID` is then empty, or names the scan that could not complete), so a job that runs
  `when: always` never reads such a scan as a pass. With no changes to scan, the job passes and both read `false`: nothing was checked. GitLab
  passes the variables to jobs of later stages and to jobs that name `valystrum-security-scan` in `needs`; after a
  scan that failed on findings, a later job runs only with `when: always` or `when: on_failure`.
- Valystrum: the **Dev Pipeline** module and **Findings**, one finding per project, rule and file. Dev Pipeline says
  why each open finding is still open: still there, keeps coming back, rotation to confirm (a secret), reopened by a
  person, on another branch (naming the branches that still have it), no branch on record, or not rechecked (no later
  scan of its branch read its file in full). A leaked secret also lands in **Data Security, Secrets**.
- The merge request, with `VALYSTRUM_GITLAB_TOKEN` set (see Setup): one comment, updated on every push, with the
  counts by severity and by kind, the three most severe findings with their remediation hints, the blast radius when
  there is one, and what was checked. A token without the right to comment posts nothing, and the scan is not affected.
  Valystrum finds its earlier comment among the merge request's 100 newest notes, so on a merge request with more
  notes than that since, it posts a new one. Without the token no comment is posted, and the blast radius shows on the
  scan's page in Valystrum's **Dev Pipeline** module.

A detected secret is only ever shown as a masked preview (`AKIA••••3456`), in the job log, the comment and Valystrum.
On a public project, anyone can read job logs and artifacts unless **Project-based pipeline visibility** (formerly
**Public pipelines**) is off (**Settings, CI/CD, General pipelines**). The log and `valystrum-reports/` name each
finding's rule, file and line, with a secret shown only as its masked preview.

## The SBOM upload

The job runs on the default branch only. It has no `fail-on-error` and cannot be told to pass on an error: it fails
the job on every way it can go wrong, so a missing inventory shows red instead of passing as an empty success. That
covers no manifest, 0 components, a generator that fails, jq that cannot be fetched, and an upload refused, or
unanswered after its four attempts. If that must not fail the pipeline, set `allow_failure: true` on the
`valystrum-sbom` job.

New components are checked against the vulnerabilities Valystrum already holds as soon as they are uploaded, and the
nightly match adds the ones it learns of later. Each component's declared licence is resolved to an SPDX id and
checked against your organisation's licence policy; a licence the policy flags raises one finding per source and
licence, not one per package, and the default policy scores an unrecognised licence high. A component whose SBOM
carries no licence is shown as licence not reported and raises no licence finding, whatever your policy says. That
covers every Python component (the Python generator reads a lock or requirements file, which carries no licences, so
Python components are never checked against the policy) and a package of any ecosystem that declares no licence. Go
modules carry the licence `cyclonedx-gomod` reads from each module's source. A complete upload closes an
unrecognised-licence finding an earlier upload raised for components that reported none. When `asset` (or the source
label) names an asset, the components are linked to it and to the service it belongs to, both as edges on the
security graph.

### SBOM inputs

| Input | Default | What it does |
|---|---|---|
| `url` | required | `https://app.valystrum.io/api/v1/<org>/sbom/ingest` |
| `source` | `$CI_PROJECT_PATH` | The label the components are grouped under. It also picks the CI key, so it must equal the project the key was issued for |
| `path` | `.` | The directory holding the manifests. Its subdirectories are not searched |
| `ecosystem` | `auto` | Every generator whose manifest is present, or a space-separated subset of `npm python go maven` (`npm` also reads Yarn and pnpm projects) |
| `asset` | empty | The name or hostname of the Valystrum asset these components belong to. Empty, they are linked to the asset whose name or hostname equals the source (case aside), or to none |
| `complete` | `false` | `true` when this job's SBOM is the whole of the source: the source's components it no longer lists are removed in Valystrum and their CVE and licence findings resolve, provided every component in it has a version (a bill with an unversioned component only adds). Leave it `false` when several jobs upload parts of one source. Valystrum honours it only for a run of the default branch: the upload names its branch and the default branch, and an upload from any other branch only adds |
| `stage` | `test` | The stage the job runs in |
| `image` | `node:26.14.0-trixie@sha256:7cac8c49096be811e6fd4b965ace0998580f863837b09ad882cc236c461ac48a` | An image with your project's toolchain (node and npm, python3 with venv, go, or mvn), bash, curl and openssl. The npm generator needs Node.js 20.18 or later and npm 9 or later |

A `requirements.txt` whose lines are not pinned with `==` gives components without a version, so with `complete: true`
its upload still only adds: Valystrum leaves the unversioned components out and takes the pinned ones as usual,
nothing is removed, and `VALYSTRUM_REMOVED` reads 0. With no line pinned, no component has a version, and the upload
is refused with HTTP 400 `No valid components found in SBOM payload`, which fails the job. With
`ecosystem: auto`, every manifest found needs its toolchain in the image (python3 with venv, go or mvn), or the job
fails. The default image is Node.js's, so set `ecosystem` to the ecosystems it has, or set `image` to one that has the
others.

The job runs one at a time (`resource_group: valystrum-sbom`), so two uploads never overlap, and with `complete: true`
it sends the pipeline's id and the commit's time: when an older pipeline's job runs after a newer one's (GitLab's
default `unordered` process mode, or a retried job), Valystrum ignores its `complete` upload rather than putting the
older set back, and the job's log says so. Install your dependencies first, in a `before_script` on the
`valystrum-sbom` job: the npm generator reads the installed `node_modules`, not the lockfile alone, and an SBOM with no
components fails the job.

With `complete: true` the job also sends its branch (`CI_COMMIT_BRANCH`) and the project's default branch
(`CI_DEFAULT_BRANCH`), and Valystrum takes the upload as the whole source only when the two are the same: an upload
from any other branch adds its components, removes none, and the job's log says why. A complete upload replaces only
the ecosystems it lists, so when a generator did not run (its manifest moved, or `ecosystem` left it out) that
ecosystem's components and their findings stay. A licence the SBOM does not report leaves the one Valystrum holds for
the component, so its licence finding stays open, and a package listed at a version Valystrum cannot compare with an
advisory (`4.17.x`, `latest`) keeps its CVE findings open.

### The generators

| Manifest | Generator | How it and everything it installs are locked |
|---|---|---|
| `package-lock.json`, `yarn.lock` or `pnpm-lock.yaml` (read from the installed `node_modules`) | `@cyclonedx/cyclonedx-npm` 7.0.1 | its whole tree from a lock file carried in the script (`npm ci`), each package by its SHA-512, fetched through your npm registry; nothing is resolved |
| `poetry.lock`, `Pipfile.lock` or `requirements.txt` (the first found) | `cyclonedx-bom` 9.0.2 | its whole tree from a hashed requirements file carried in the script (`pip --require-hashes --no-deps`), each wheel by its SHA-256, in a virtual environment; nothing is resolved |
| `go.mod` | `cyclonedx-gomod` 1.12.0 | `go run` at that version builds from the module's own `go.sum`, every module checked against Go's checksum database (sum.golang.org) |
| `pom.xml` | `cyclonedx-maven-plugin` 2.9.3 | the plugin's version fixes every dependency's version, each checked against the repository's checksums (`--strict-checksums`) |

Each generator is pinned to its newest release of 2026-12-06. The Python lock covers CPython 3.9 and later on Linux
(x86_64 and aarch64); the npm generator runs without its optional schema validators, which Valystrum does not need
because it reads the components itself. Several ecosystems in one directory are merged into
one component list. The SBOM is kept as the job's `cyclonedx` report (`valystrum-reports/sbom.cdx.json`), only when the
job succeeds and for your instance's default artifact expiry, and the job sets `VALYSTRUM_COMPONENTS` and
`VALYSTRUM_REMOVED` for later jobs.

Not read: `npm-shrinkwrap.json` alone, Yarn Plug'n'Play (it installs no `node_modules`: set `nodeLinker:
node-modules` for the job), the other packages of a pnpm workspace (`pnpm-workspace.yaml`: the root package's
dependencies are read, and the log warns), Gradle, .NET, Cargo, Composer and RubyGems. A directory with none of the
manifests fails the job with `No supported manifest found`. Only the npm generator needs the dependencies installed
first (`npm ci`, `yarn install --frozen-lockfile` or `--immutable`, `pnpm install --frozen-lockfile`), and a
`yarn.lock` or `pnpm-lock.yaml` with no `node_modules` beside it fails the job and says so; the Python generator
reads its lock or requirements file, and the Go and Maven generators resolve the modules themselves.

The npm generator is installed in a directory of its own, through the registry your project's npm configuration
names. A registry that needs credentials needs them in the user configuration (`~/.npmrc`), not only in the
project's `.npmrc`: copy them there in the job's `before_script`, for example `cp .npmrc ~/.npmrc`.

### Several directories

The component's job is always named `valystrum-sbom`, so including the component twice gives one job, not two. The
component's own job reads the directory its `path` input names; for manifests in further directories, add a job per
directory that extends it and installs that directory's dependencies:

```yaml
valystrum-sbom-billing:
  extends: valystrum-sbom
  variables:
    VALYSTRUM_PATH: services/billing
  before_script:
    - (cd services/billing && npm ci --ignore-scripts --no-audit --no-fund)
```

Each such job uploads under the project's one source, so leave `complete` false on all of them. Otherwise each upload
removes the others' components. To remove what is gone, either scan once from a manifest that covers every module (a
Maven aggregator `pom.xml` is built with `makeAggregateBom`) with `complete: true`, or give each module its own source.
In that case, issue a key for exactly that label (for example `acme/mono/billing`; each label takes a repository
slot), store its secret as a variable of its own, and set `VALYSTRUM_SOURCE`, `VALYSTRUM_SECRET: $<that variable>`
and, so that its upload removes what the module no longer lists, `VALYSTRUM_COMPLETE: "true"` on the module's job.

### A project that is renamed, moved or archived

Components are kept per source, and only a complete upload or a person removes them. A project that stops uploading
keeps its components and their open CVE and licence findings. That includes an archived project and one renamed or
moved, whose `CI_PROJECT_PATH` (and with it the default `source`) has changed. Such a source shows as stale under
**SBOM & Licences** after 30 days. On the source's page, **Retire source**, confirmed in a second step, removes its
components and resolves their open CVE and licence findings, noted that the source was retired. Accepted risks and
false positives stay as they are. A member who may upload an SBOM may retire a source, there or with
`POST /api/v1/<org>/sbom/retire` and `{"source": "<the label>"}` from a signed-in session. A later upload under the
same label starts it again.

The scan's findings are kept per project path too. Rebind the key to the new path (Troubleshooting, HTTP 401): the
rebind moves the old path's findings to the new one, a finding you accepted or marked a false positive included,
with your verdict (noted `Moved: the repository <old> is now <new>`), and its scans and its **Data Security, Secrets**
rows with them, so the new path's scans refresh and close them. A Secrets row that moves keeps naming the old path as
its repository, since its fingerprint was made under that name. A finding the new path already has stays where it
is. With a key issued for the new path instead, nothing moves: close the old path's findings in **Findings**.
Alternatively, keep the old name: leave the key as it is and set the `repo` and `source` inputs to the path it names.

A project that still exists but rarely changes shows as stale too. The scan and SBOM jobs also run in a scheduled pipeline of the
default branch (**Build, Pipeline schedules**), which keeps its SBOM fresh; the scan then reads the last commit's change
again.

## What is sent, and what never is

The scan sends the project path, the branch (a merge request's source branch), the commit, the merge request's number,
the commit's committer time (`committedAt`, never later than now), the project's default branch (`defaultBranch`), the
pipeline's id (`sequence`, a number that grows with each run), the diff (base64) and, with `send-file-contents`, the
changed files' contents, with every other Terraform file of each directory a changed one is in and that directory's
list (`modules`): at most 300 files, each at most 512,000 bytes, about 1.5 MB in all, binary files never (a file left
out is named in the log and `summary.md`, and its code and IaC are not analysed). A request over 2 MB is sent without
the files, so only secrets are scanned and the job fails unless `fail-on-error: false`; one still over 2 MB without them is refused with
HTTP 413. With `VALYSTRUM_GITLAB_TOKEN` set, a merge request's scan also sends that token, your GitLab's API URL
(`CI_API_V4_URL`) and the project's numeric id, used for the comment and never stored.

When `repo` (the scan) or `source` (the SBOM upload) is the project's own path, as by default, the job also names the
project's host and numeric id: `repositoryProvider` (`gitlab`) and `repositoryId` (`CI_PROJECT_ID`, which a rename
or a move keeps), with nothing to set. With Valystrum v0.50.0 and later the scan and the upload are filed under the
project's GitLab record, never another host's record of the same name, so a project linked to an asset counts them
against that asset. The id only confirms a record that already holds it under that name and never renames one: a
renamed or moved project is followed once you rebind its key (A project that is renamed, moved or archived). An
earlier Valystrum ignores both fields.

The diff carries every changed file's text, whatever a `.gitattributes` or the runner's diff settings say, and a
deleted file as its header alone. A binary file (a NUL byte in the first 8000 bytes of its committed content, git's
own test) goes after the text files as its printable text (split at NUL bytes and line ends, pieces of three or more
characters kept with their tabs, UTF-16 read without its NUL bytes), up to 64 KB a file and 512 KB and 200 files in all (a file over 8 MB is counted, not read, and a scan that cannot read one fails), headers counted, within the 2 MB the request carries, so a key in it is still found (reported at line 0); a file
cut or left out there is counted in the summary, and the job fails like any scan that did not finish, unless
`fail-on-error: false`. To scan such a change without that opt-out, leave the large binary files out with an exclude pathspec in
`paths` (`:(exclude)*.pdf`, or `. :(exclude)models/`): what it leaves out is not read for secrets either. The lockfiles (`package-lock.json`, `yarn.lock`,
`pnpm-lock.yaml`, `poetry.lock`, `Gemfile.lock`, `go.sum`, `Cargo.lock`), which Valystrum never reads for secrets, are
left out by their exact name at the end of a path. A key moved into a lockfile, or past a binary file's cut, is not
read in its new place, and its old finding closes as a secret whose rotation Valystrum asks for. A request refused
with HTTP 413 is not scanned at all, the summary says so, and the job fails: a large text file added beside a key
brings that about, so only `fail-on-error: false` lets it pass, and with it such a change.

Two smaller requests to the same URL carry only the project path and a branch. A pipeline that names no commit before
it first asks for the commit of the branch's last scan, and `valystrum-branch-deleted` sends the merge request's
source branch, to say that the merge request ended.

The SBOM upload sends the CycloneDX SBOM the generators made (with several generators, their component lists merged
into one), from which Valystrum reads each component's name, version, purl and licences, with the source label, the
asset name and `complete`, and with a complete SBOM the pipeline's id (`sequence`), the commit's committer time
(`committedAt`), the branch (`branch`) and the default branch (`defaultBranch`). Each request is signed with HMAC-SHA256 over `"<unix seconds>.<body>"` under your CI secret, in the
header `X-CS-Signature: t=<seconds>,v1=<hex>`; Valystrum accepts a signature once and within five minutes, so every
retry is signed afresh. The job retries on no answer, 408, 429 and 5xx (three attempts for the scan and each smaller
request, four for the SBOM).

Never sent: the CI secret itself, CI/CD variables other than `VALYSTRUM_GITLAB_TOKEN` when you set it, files the change
did not touch, the repository's history, or anything the job's image holds besides the files above. Valystrum does not
keep the diff or the files, but for one case: when closing the findings a scan no longer finds fails on Valystrum's
side, that scan keeps the files sent with it and the paths its diff touched, encrypted, until a later completed scan
of the project runs the close again and deletes them (a project that is never scanned again keeps them). It scans
them and keeps the scan record (project, branch, merge request, commit, its time, the pipeline's id and the default
branch, the verdict, what was checked and the blast radius, and, when a renamed file's findings could not be moved,
its old and new paths until a later scan moves them), each finding (rule id, `file:line`, the rule's message, which a
rule can write to name the flagged expression, and its remediation hint; a secret only as its masked preview), also as
a Finding in the Findings register with every branch's latest read of its file (the branch, the commit's time or the
arrival, the pipeline's id, and whether the finding was there), a leaked secret in **Data Security, Secrets** as its
masked preview, its location and a one-way fingerprint, and the SBOM's components. All of it is kept for as long as
your organisation exists in Valystrum.

## Troubleshooting

| Symptom | Cause |
|---|---|
| `VALYSTRUM_SECRET is empty` (the job fails whatever `fail-on-error` says) | The pipeline cannot read `CS_WEBHOOK_SECRET`: the name differs, the variable is protected and the branch is not, or the merge request comes from a fork (its pipeline runs in the fork's project, without your variables; run fork pipelines in the parent project if you trust the change: see [What it compares, and the branch](#what-it-compares-and-the-branch)) |
| `This is not a git checkout` (the job fails whatever `fail-on-error` says) | The job ran without the repository's working copy, for example with `GIT_STRATEGY: none`: the scan needs the clone to diff the change (`valystrum-branch-deleted` needs none: it scans nothing) |
| `Valystrum could not be told that <branch> is gone: its findings stay as they are.` | `valystrum-branch-deleted` could not reach Valystrum, or was refused (a wrong secret, a plan below Gold, a suspended organisation). What only that branch carried stays open until a scan of the default branch reads the file without it, or until you close it in **Findings**. The job fails (with `fail-on-error: false` it passes with a warning), but it is allowed to fail (`allow_failure: true`), so the pipeline only shows it as a warning and never fails on it: rerun the job, or close what only that branch carried by hand. An answer that is not Valystrum's (a proxy's page) counts as not told |
| `No changes to scan.` | The diff is empty: nothing changed under `paths`, or the base was not reachable |
| `Base '...' is not in this clone; falling back to the previous commit` | The base could not be fetched, so only the last commit was scanned. Set the project's Git depth (**Settings, CI/CD, General pipelines**) to 0, or `GIT_DEPTH: 0` on the job |
| `No branch named (VALYSTRUM_BRANCH)` | A pipeline with no branch, such as a tag pipeline your own `rules` added (the component runs only in merge request pipelines and on the default branch): the scan gates the change but closes nothing in Valystrum |
| HTTP 401 `Invalid signature: sign with this repository's CI key` (the scan and the SBOM upload alike) | One answer for each of these, so it tells nobody which organisations exist or which projects have a key. A wrong or rotated secret in `CS_WEBHOOK_SECRET` (see **Rotating and revoking the key** under Setup). The organisation slug in the job's `url` is wrong. Or there is no active key for this project (there is no organisation-wide key to fall back on): step 1 was not run for it, or the key names the project differently from `CI_PROJECT_PATH` (case and groups included), or the project was moved or renamed. Rebind the key: `PATCH /api/v1/<org>/pipeline/config/<keyId>` with `{"repo": "<new path>"}` (the key's id is in `GET /api/v1/<org>/pipeline/config`). The rebind keeps the secret, so `CS_WEBHOOK_SECRET` needs no change; it is made over the API from a signed-in admin session, not in **Settings, CI pipeline keys**. The rebind moves the old path's findings, scans and Secrets rows to the new path (see [A project that is renamed, moved or archived](#a-project-that-is-renamed-moved-or-archived)). If the new path ever had a key of its own, revoked or not, the rebind is refused with HTTP 409, which names the way out: issue a key for the new path in step 1 instead, store its secret in `CS_WEBHOOK_SECRET`, and revoke the old path's key. A moved or renamed project then uploads its SBOM under its new path; the components uploaded under the old path stay in Valystrum, with their open findings, until you retire that source (see [A project that is renamed, moved or archived](#a-project-that-is-renamed-moved-or-archived)) |
| HTTP 401 `Signature timestamp outside the five-minute window` | The runner's clock is off by more than five minutes |
| HTTP 401 `Signature already used` | The same signed request reached Valystrum twice. Each attempt, retries included, is signed afresh, so look for a proxy between the runner and Valystrum that replays requests |
| HTTP 403 `FeatureLocked` | The organisation is below the Gold plan |
| HTTP 403 `Organization is suspended` | The organisation is suspended in Valystrum: scans and SBOM uploads are refused until it is reinstated |
| SBOM upload: HTTP 400 `No valid components found in SBOM payload` | No component in the SBOM has both a name and a version, for example from a `requirements.txt` with no line pinned with `==` |
| HTTP 413 | The scan's request is over 2 MB even without file contents (narrow it with `paths`), or the SBOM is over 8 MB. A scan refused so checked nothing, and the job fails, unless `fail-on-error: false` |
| HTTP 429 | More than 60 scan requests (a scan, or one of the two smaller requests beside it: the last-scanned-commit query a pipeline makes when it names no commit before it, and the call of `valystrum-branch-deleted`), or 30 SBOM uploads, a minute for the organisation, counted only once a request's signature checks out; or more than 300 scan requests, or 150 SBOM requests, a minute from one address, signed or not (runners behind one NAT share an address). See **Known issues** below the table |
| Every run fails with ``could not complete the scan (`scan_error`)`` | The platform's scanner failed after it accepted the request: nothing was checked. With `fail-on-error: false` the run passes with that warning instead. ``(`unreadable answer`)`` or ``(`errors in the answer`)`` is an answer that was not Valystrum's verdict, a proxy's page for one |
| Code analysis reported as `not_configured`, `timeout`, `error` or any status but `ok`, files sent | Only the checks named ran, and the job fails, unless `fail-on-error: false`. A `timeout` is a change set the engines could not finish in their 20 seconds, or a scan that waited behind two others the platform was already running |
| Code analysis and IaC checks reported as `no_files` | No file was sent for analysis: `send-file-contents` is false, or every changed file was deleted, binary or over a size cap (each named in `summary.md`). Only secrets were checked, and the job passes on them. When the request went over 2 MB and was sent without the files, the job fails, unless `fail-on-error: false` |
| `jq is not installed, and jq 1.8.2 could not be fetched` | The image has no jq and the runner cannot reach github.com (or is not x86_64 or aarch64): use an image with jq. Both jobs fail on it (the scan job passes only with `fail-on-error: false`) |
| `python3`, `go` or `mvn`: `command not found` in the SBOM job, or `ensurepip is not available` | `ecosystem: auto` found that ecosystem's manifest, but the image lacks its toolchain: set `ecosystem` or `image` |
| `No supported manifest found` or `0 components` | No manifest in `path` (a Gradle, .NET, Cargo, Composer or RubyGems project has none the job reads: see [The generators](#the-generators)), or the dependencies were not installed before the job |
| `$'\r': command not found` | The job ran a copy of the script with Windows line endings; use the component as published |

**Known issues.** The scan tries up to three times when there is no answer or the answer is 408, 429 or a 5xx,
waiting up to 120 seconds for each attempt. A retry after a timeout or a 5xx that came after the platform had started
the scan runs it a second time, and you see two scans for one commit. A scan still refused with 429 after three
attempts fails the job, unless `fail-on-error: false`.

## Updating

Releases follow semantic versioning. Move your pin (the `2.0.0` in each include) to a new release when you choose to;
the rules the scan applies live in Valystrum and change with the platform, not with this project.

The 1.0.0 templates differ from what this README describes: their `fail-on-error` is off by default, so a scan that
could not run or finish passes with a warning; they post no merge request comment and add no
`valystrum-branch` jobs, so a merge request that ends tells Valystrum nothing; they send a fork's branch under its bare
name, so a fork's `main` counts as your default branch; a pipeline that names no commit before it is compared with the
previous commit alone; a file moved into or out of `paths` does not take its findings along, and a file whose path has
a non-ASCII character or a double quote is not sent for code analysis; Go modules carry no licence, and with several
ecosystems in one directory, npm packages nested under another are left out; and their complete SBOM upload carries
no pipeline id, so an older pipeline's upload that runs last is taken. [CHANGELOG.md](CHANGELOG.md) lists every change
under 2.0.0.

With Valystrum v0.27.0 and later, templates from before this release close no Terraform finding: they send no list of
a changed Terraform file's directory, so no Terraform file counts as read. Their complete SBOM upload names no branch,
so it adds its components and removes none. Update the templates to close both again.

Those changes also need Valystrum v0.22.0 or later, as do a finding taken off the gate by a verdict in Valystrum, an
inline suppression reported and recorded as an accepted risk, and a component shown as licence not reported. Against
an earlier Valystrum the scan and the SBOM upload run and gate as before, no comment is posted, and nothing records a
merge request's end, although `valystrum-branch-deleted`'s log says Valystrum was told.

The script inside each template is written from one canonical copy in the Valystrum repository, which also serves the
Azure Pipelines, AWS CodeBuild and Google Cloud Build integrations, so a fix lands in all of them in the same change;
it reaches your pipelines when you move your pin to the release that carries it.
