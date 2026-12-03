# CI/CD: configured checks and actual deployment boundaries

[Project overview](../README.md) · [Pipeline YAML evidence](../evidence/gitlab-ci.snapshot.yml)

This is a detailed account of the private GitLab `stage` pipeline at `cba197651a813f1fd76222d5eefd87da6f6b894d`, not a claim that GitHub runs the application or that the latest pipeline passed. The public repository contains documentation only.

## What the YAML establishes

The supplied snapshot preserves every nonblank, non-comment line of the inspected `.gitlab-ci.yml`, verified by exact comparison. Comment-only lines and blank lines were removed, and an evidence header was added. Variable references remain; no credential values are supplied. The original source file's SHA-256 is `a07c111ddea77387a8d1c018f04b5e1d84c80d36a50080d9b49522dfd5564a1d`.

The YAML documents the configured pipeline; it is not a pipeline execution log.

The snapshot deliberately lives under `evidence/`, not an executable GitLab root or GitHub Actions directory. It references private scripts and cannot run as a standalone public project.

## Pipeline structure

Stages run in order: **lint → security → test → build → deploy**. Jobs within a stage may run concurrently when runners are available. Most jobs use Node 22 images. Shared setup caches `.npm/` under a branch-specific key and runs `npm ci --cache .npm`; individual jobs can replace that setup.

The common rules admit merge-request, `main`, and `stage` pipelines when relevant files change. Paths include application/shared packages, scripts, infrastructure, deployment configuration, dependency manifests and root TypeScript/Vitest configuration. `hotfix/*` branches bypass the changes filter. Other branch pushes are not automatically covered by that common rule.

Documentation-only changes generally skip those jobs. Important exceptions are the main-only preflight and manual merge-request autofix job. Scheduled scanning has separate rules. Schedule cadence and enabled schedules are GitLab settings, not established by YAML alone.

**A `docs:` commit-message prefix does not suppress CI.** Both the inspected stage snapshot and the current local main configuration have an unconditional main-branch rule for `deploy:preflight`. Docs-only main pushes can therefore still create a pipeline and run preflight, despite the broader wording in older configuration comments. Path-based job filtering also does not disable the hosting providers' separate automatic deployments. No pipeline or hosting settings were changed for this documentation release.

## Job-by-job account

| Job | Trigger | Work | Blocking? |
| --- | --- | --- | --- |
| `lint` | Common code-path rules | Ignore-scripts dependency installation; `npm run lint` | Yes |
| `security:audit` | Common code-path rules | Production-dependency audit at critical threshold | Yes |
| `security:snyk` | Main root-package changes or schedule | Critical-threshold Snyk scan, best-effort monitor snapshot and Slack alert | No: `allow_failure: true` |
| `test:unit` | Common code-path rules | Vitest suite with explicit exclusions and test-database binding | Yes |
| `test:critical` | Common code-path rules | Critical inventory, source skip guard and parsed-result checks | Yes |
| `test:typecheck` | Common code-path rules | `npx tsc --noEmit` | Yes |
| `coderabbit:autofix` | Manual on merge requests | Bounded agent edits for review feedback; orchestrator publication | No; optional manual action |
| `build:api` | Common code-path rules | `npm run build -w @pdrift/api` | Yes |
| `security:nightly:audit` | Schedule | Production npm audit, best-effort Slack alert | No |
| `security:nightly:semgrep` | Schedule | Semgrep ERROR-severity scan of apps/packages | No |
| `deploy:preflight` | Main branch | Repository/migration/secret-name preflight script | Yes within GitLab |
| `verify:stage-env` | Stage branch and its listed code changes | Echo branch/environment metadata; environment action `verify` | Yes, but not deployment or application validation |

“Blocking” describes GitLab job failure policy. It does not establish that independently configured hosting providers wait for this pipeline.

## Dependency and security checks

The blocking npm audit uses `--omit=dev --audit-level=critical`: it is not a zero-vulnerability gate for all dependencies. The job inherits the ordinary install before running a second `--ignore-scripts` install in its script. Therefore it must not be described as entirely protected from package lifecycle scripts.

Snyk's executable threshold is `critical`, despite historical output strings saying “high+.” Exit 1 is treated as findings, a Slack alert is attempted, and the job exits unsuccessfully; `allow_failure` still permits the pipeline to continue. Other Snyk exit codes are logged as inability to complete rather than enforced scan failures. Monitoring upload is best effort. A successful overall pipeline cannot establish a completed clean Snyk scan.

Scheduled npm audit also permits failure at pipeline level. Scheduled Semgrep uses an unpinned `latest` image and `--config auto --severity ERROR`. Its command lacks `--error`; do not assume every finding causes a nonzero exit or notification. Slack notification failure is tolerated. These are useful inspection paths, not proof that all findings block delivery.

The inspected local pre-commit hook has Semgrep disabled, despite older comments saying it moved there. Its remaining Snyk path can skip when tooling or authentication is missing. Local hooks are not substitutes for independently enforced CI gates.

## Database tests and skip resistance

Both unit and critical jobs bind `DATABASE_URL` to `TEST_DATABASE_URL` in the running shell before executing tests. They declare GitLab environment `stage` with action `prepare`; that declaration does not itself create a database or deploy a stage application.

Test global setup checks a nonempty test URL and validates the effective endpoint against an allowed fingerprint, normalizing pooler host naming. This helps reject a misdirected configured endpoint. It is not proof of fresh per-run isolation, complete cleanup or an independently provisioned disposable database. Endpoint identifiers and credentials are intentionally absent from this public account.

The broad unit command excludes the infrastructure, research and code-agent applications and the live quorum index test. Thus it is not literally every test in the repository.

The critical inventory covers six files: API authentication, uploads, upload callbacks, videos and tipping, plus shared quorum consensus. Its guard rejects skip/todo/exclusion markers. The runner parses Vitest JSON and rejects missing inventory files, empty suites, skipped/todo cases and failed execution. This addresses the failure mode where an unavailable service silently turns meaningful coverage into green skipped tests. It does not establish full end-to-end media processing, blockchain settlement or external provider correctness.

## Manual review remediation

The CodeRabbit autofix job is manually invoked on merge requests. Its orchestrator filters for the trusted review-bot identity, limits budget and turns, and provides the editing agent file tools without shell, network or subagents. The orchestrator stages explicit paths and can push with a service credential. Dependencies install with lifecycle scripts disabled in this job.

This is a state-changing operation, not a passive scanner. Trusted-bot filtering does not turn all reviewed text into trusted instructions or establish that untrusted merge requests are safe to execute. Repository permissions, protected variables, review and normal authorization remain important. No autofix action was invoked while preparing this documentation.

## Preflight and its limitations

The main-only script checks several deployment risks, but not all checks run in CI:

- Branch synchronization is skipped in CI.
- Tracked working-tree changes are treated as a warning-style exit condition, distinct from hard migration/secret failures.
- Migration inspection uses regex checks on the last five migration filenames; this is not comprehensive semantic validation of all schema changes.
- Secret checks inspect staged filenames rather than proving repository contents are secret-free.
- Build-directory validation is skipped in CI.

The script distinguishes warning exit 1 from hard exit 2, but the YAML does not exempt exit 1: either nonzero exit can fail this job. Passing preflight is consequently neither a full security audit nor proof of a deployable frontend/backend pair.

## What actually deploys

The inspected DigitalOcean app specification selects `main` with automatic deployment, and defines a `PRE_DEPLOY` database-migration job running the project's custom SQL migrator. The migrator tracks applied numbered SQL files. Migration execution is a production write and is not performed by this public evidence snapshot.

Vercel builds/hosts the frontend separately, using its project configuration. The GitLab YAML builds the API, not a complete frontend release. No evidence here establishes that hosting auto-deploys are serialized behind every GitLab quality gate.

`verify:stage-env` only prints metadata. It must not be called a stage deployment, health check or smoke test.

## Blue-green deployment: substantial preparation, unfinished integration

The repository includes a blue-green deployment strategy, an operational runbook, a prerequisite/decision checklist, preflight and smoke-check scripts, and frontend/API recovery helpers. **The safe-deployment scaffolding exists; a complete blue-green release pipeline is not implemented.**

| Component | What exists | Remaining boundary |
| --- | --- | --- |
| Pre-deployment checks | `preflight.mts`, invoked by the main-branch GitLab job | Does not control the hosts' independent automatic deployment triggers. |
| Post-deployment smoke checks | `post-deploy-smoke.mts` checks API health, video listing, homepage and FAQ; timeouts and optional Slack failure notification | Operator-run; not wired into the supplied pipeline. Preview mode still targets the production API, and the script does not authenticate through the demo password gate. |
| Frontend recovery | Confirmation-gated helper promotes a supplied previous Vercel deployment | Manual operation, not health-triggered rollback or coordinated full-stack recovery. |
| API recovery | Helper lists/selects a previous deployment and asks for confirmation | Its actual command creates a deployment without passing the selected deployment ID. Completing a real rollback path remains necessary. |
| Operational documentation | Runbook covers preflight, deployment, smoke checks, frontend/API failures, migration failures and full-stack incidents | Some historical commands and status notes predate the current configuration; the implementation boundaries in this table take precedence. |
| Traffic switching | Plans compare dual API applications, hosted replacement deployment, and self-hosted containers behind a reverse proxy | No implemented blue/green traffic-switching job in this pipeline. Frontend rolling-release activation remains a documented follow-up. |
| Monitoring and automatic recovery | Proposed health, error-rate, latency and Sentry triggers | The runbook explicitly marks automatic rollback triggers as not wired. |
| Database recovery | Runbook describes rollback SQL and point-in-time recovery as recovery paths | Per-migration recovery and application/schema compatibility are separate requirements; an application rollback does not undo a migration. |

The proposed operating sequence is to validate a candidate release, run smoke checks, promote or switch traffic, observe health and recover if necessary. Today, the documented deployment path still relies on hosting-provider auto-deploys followed by operator checks. Finishing the blue-green work means connecting those pieces into a controlled promotion path, completing API recovery, and rehearsing database-compatible rollback. The eventual fully self-hosted direction would also need its own traffic-switching and recovery integration.

## Publication and reproducibility limits

No runner capacity, current provider configuration, protected-variable policy, pipeline pass rate, dependency vulnerability status or deployment health was certified. Reproducing the pipeline would require the corresponding source/scripts, service access, database safeguards and reviewed CI settings. Those materials are intentionally not published in this documentation-only release.
