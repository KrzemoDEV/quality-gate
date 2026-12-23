# quality-gate

Reusable GitHub Actions workflows that give every KrzemoDEV repository the same security gate: one required
check per pull request, plus a nightly re-scan.

| Workflow | What it does |
|---|---|
| `.github/workflows/scans.yml` | gitleaks (commits the event adds), Semgrep CE (diff-aware on pull requests, ERROR and WARNING block), zizmor over workflows (medium+), new-dependency check (added NuGet/npm packages must exist, be old enough and have downloads). With `cve: true`: osv-scanner over all lockfiles and `dotnet list package --vulnerable` (High/Critical block). Writes SARIF for SonarQube import. |
| `.github/workflows/gate.yml` | The whole gate for a repository without a .NET build: `scans.yml`, optional SonarQube CLI analysis, a verdict job `quality-gate`, and the nightly alert. |
| `.github/workflows/notify.yml` | Telegram message for a failed nightly run. |

Scanner images are pinned by digest. Pin these workflows by commit SHA, never by branch or tag.

## Use

```yaml
jobs:
  gate:
    uses: KrzemoDEV/quality-gate/.github/workflows/gate.yml@<sha>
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

## Exceptions

- Semgrep: `// nosemgrep: <rule-id> -- <reason>` on the line, or `.semgrepignore`.
- gitleaks: fingerprint in `.gitleaksignore`; synthetic credentials in test fixtures: `.gitleaks.toml` extending the
  default config with an `[[allowlists]]` entry limited by `targetRules` and `paths` (e.g. `^(/repo/)?tests/`).
- osv-scanner: `[[IgnoredVulns]]` with `ignoreUntil` and `reason` in `osv-scanner.toml`.
- New dependency younger than the minimum age: input `deps-allow`.

Every exception carries a reason; time-boxed ones carry an expiry date.
