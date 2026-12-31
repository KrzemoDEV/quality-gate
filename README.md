# quality-gate

Reusable GitHub Actions workflows that give every KrzemoDEV repository the same security gate: one required
check per pull request, plus a nightly re-scan.

| Workflow | What it does |
|---|---|
| `.github/workflows/scans.yml` | gitleaks (commits the event adds), Semgrep CE (diff-aware on pull requests, ERROR and WARNING block), zizmor over workflows (medium+), new-dependency check (added NuGet/npm packages must exist, be old enough and have downloads), vulnerable dependencies the change brings in (osv-scanner over the lockfiles it touches, base vs HEAD; High/Critical block). With `cve: true`: osv-scanner over all lockfiles and `dotnet list package --vulnerable` (High/Critical block). Writes SARIF for SonarQube import. |
| `.github/workflows/mutation.yml` | Stryker.NET per test project (`stryker-config.json` sets the break threshold). Pull requests and pushes: only the targets the change touches, `--since` the merge base (or the previous head), so the threshold applies to the changed files. Schedule and manual runs: every target in full. |
| `.github/workflows/gate.yml` | The whole gate for a repository without a .NET build: `scans.yml`, optional SonarQube CLI analysis, a verdict job `quality-gate`, and the nightly alert. |
| `.github/workflows/sonar-tailnet.yml` | SonarQube CLI analysis from a GitHub-hosted runner (public repositories): the runner joins the tailnet as an ephemeral tagged node through workload identity federation (GitHub OIDC, no stored key) for this job only; imports SARIF and coverage artifacts of the same run. |
| `.github/workflows/notify.yml` | Telegram message for a failed nightly run. |

Scanner images are pinned by digest. Pin these workflows by commit SHA with the release tag as a comment, never by
branch or tag alone.

## Versions

Releases are tags `vMAJOR.MINOR.PATCH` on `main` (tags cannot be moved or deleted). Callers pin the tagged commit:

```yaml
uses: KrzemoDEV/quality-gate/.github/workflows/scans.yml@<sha> # v1.1.0
```

Dependabot (`package-ecosystem: github-actions`) reads the comment and opens a pull request when a newer tag exists;
the pull request runs the gate like any other. Major = an input or required secret changed or a new check blocks;
minor = new optional input or rule; patch = fix.

Before tagging, `gate.yml` must call `scans.yml` and `notify.yml` at a commit whose copies equal the ones on `main`.

## Use

```yaml
jobs:
  gate:
    uses: KrzemoDEV/quality-gate/.github/workflows/gate.yml@<sha> # v1.1.0
    with:
      sonar-project-key: krzemodev_<repo>   # or `sonar: false`
      chat-id: ${{ vars.TELEGRAM_CHAT_ID }}
    secrets:                                 # explicitly, never `inherit`
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
      TELEGRAM_BOT_TOKEN: ${{ secrets.TELEGRAM_BOT_TOKEN }}
```

Make `gate / quality-gate` the required status check. Repositories with a .NET build call `scans.yml` directly
and wrap their build in `dotnet-sonarscanner`; their own `quality-gate` job is the required check.

Run the nightly variant on `schedule` (and `workflow_dispatch`) with `cve: true`.

A .NET repository with mutation testing calls `mutation.yml` from CI (its verdict job accepts `success` and
`skipped`) and from the nightly workflow, with the same `solution` and `targets`; the usage is in the header of
`mutation.yml`.

A public repository composes `scans.yml` (`runs-on: '["ubuntu-latest"]'`), `sonar-tailnet.yml` and its own
`quality-gate` verdict job; the usage is in the header of `sonar-tailnet.yml`. The calling job needs
`permissions: { contents: read, id-token: write }`. Skip it for pull requests from forks and from Dependabot:
GitHub gives them no OIDC token.

## Exceptions

- Semgrep: `// nosemgrep: <rule-id> -- <reason>` on the line, or `.semgrepignore`.
- gitleaks: fingerprint in `.gitleaksignore`; synthetic credentials in test fixtures: `.gitleaks.toml` extending the
  default config with an `[[allowlists]]` entry limited by `targetRules` and `paths` (e.g. `^(/repo/)?tests/`).
- osv-scanner: `[[IgnoredVulns]]` with `ignoreUntil` and `reason` in `osv-scanner.toml`.
- New dependency younger than the minimum age: input `deps-allow`.

Every exception carries a reason; time-boxed ones carry an expiry date.
