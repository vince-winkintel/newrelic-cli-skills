# newrelic-cli-skills

An [OpenClaw](https://openclaw.ai) agent skill for monitoring, querying, and managing New Relic observability data via the `newrelic` CLI.

## What It Does

- **Performance triage** — identify slow transactions, DB bottlenecks, and error spikes
- **NRQL queries and macros** — run ad-hoc queries and manage reusable organization-scoped expressions; macro writes require explicit approval and impact review
- **AI Monitoring** — find AI-enabled applications and inspect LLM token, error, tool, embedding, and message telemetry; discover datasets and versions, read records, and create datasets from approved CSV/JSON uploads; deletion requires explicit approval
- **Deployment markers** — record releases so you can correlate deploys with performance changes
- **Alert and incident inspection** — query incident telemetry and inspect entity alert severity without mutating alert configuration
- **Infrastructure monitoring** — host CPU, memory, disk, and process metrics
- **CLI and agent diagnostics** — check CLI profile/connectivity and agent reporting; live validation telemetry and nrdiag download/execution require explicit approval, with separate authorization for diagnostic-data uploads
- **New Relic identity and access management** — inspect and administer authentication domains, users, groups, memberships, roles, permissions, and access grants

The skill activates only for requests that name New Relic, NRQL, or the newrelic CLI.

## Requirements

- [`newrelic` CLI](https://github.com/newrelic/newrelic-cli) installed
- `NEW_RELIC_API_KEY` — User key (starts with `NRAK-`)
- `NEW_RELIC_ACCOUNT_ID` — Numeric account ID

Dataset search, version listing, and deletion require CLI **>=v0.117.0**; record
reads and CSV creation require **>=v0.117.7**, and JSON creation **>=v0.117.8**. See the self-contained
[dataset reference](aimonitoring/references/datasets.md) for flags, scope, limits,
upload/record behavior, and deletion safeguards. These feature minima do not replace earlier workflow minima.

## Install CLI

Use Homebrew on macOS, the verification-gated Scoop route on Windows x86_64,
or a checksum-verified archive from the official New Relic CLI releases page.

Upstream [installation guidance](https://github.com/newrelic/newrelic-cli/blob/607819c84ccc0d75f2a28680811a3aed778d126f/README.md#installation--upgrades)
states that Snap is no longer published: its last release was **0.68.7 (May 2023)**
and existing Snap installations receive no updates. Linux Snap users should use
the checksum-verified manual release-archive route in Option 3. Upstream instructs
operators to run `sudo snap remove newrelic-cli` before reinstalling; removal and
installation require operator authorization, not automatic execution. After
migration, check `command -v newrelic` and `newrelic --version`; stop if the shell
still selects `/snap/bin/newrelic` or reports the old version. This is
upstream-attributed guidance, not a local test of Snap or any installer.

### Option 1: Homebrew (macOS)

```bash
brew install newrelic-cli
```

### Option 2: Scoop (Windows x86_64)

The v0.117.8 tag manifest selects **v0.117.7**. The retained default-branch
observation from 2026-12-08 selects **v0.117.6**; it is historical, not a current
bucket check. The v0.117.6 tag's manifest selects **v0.117.5**. See the
[dated source observations](references/installation.md#current-scoop-selection)
for immutable revisions and verification limits. The retained 2026-12-02 archive
hash and layout validation applies only to **v0.117.4**, not any newer selection.
Scoop is permitted
only after the [Scoop verification procedure](references/installation.md#scoop-verification-procedure-windows-x86_64):
add the official bucket, verify its source, inspect its selected manifest, and check
the exact URL, hash, and executable path before installation. Stop on any missing or
mismatched value; never use `--skip-hash-check` (`-s`). The bucket-qualified install
command in that procedure prevents selecting a same-named app from another bucket.
Installation and signature authenticity were not tested. The reference retains
immutable provenance, exact hashes, and historical failures.

### Option 3: Manual install from official releases

1. Open https://github.com/newrelic/newrelic-cli/releases and select an explicit release.
2. Download the archive for your OS/architecture and that same release's official checksum manifest.
3. Compute the archive's SHA-256 and compare it with the manifest entry for the exact filename
   (for example, PowerShell `Get-FileHash -Algorithm SHA256 <archive>` or macOS `shasum -a 256 <archive>`).
   Compare hexadecimal hashes case-insensitively: PowerShell prints uppercase while
   the release manifests use lowercase. Stop if the checksum is missing or differs;
   never bypass verification. A match detects corruption and manifest drift, not
   release authenticity: an attacker able to replace both files can preserve the match.
4. Only after a match, extract it and move `newrelic` (Windows: `newrelic.exe`) into a directory on your `PATH`.
5. Run `newrelic --version` and confirm it reports the release you selected before configuring credentials.

The [installation reference](references/installation.md) records the verified Windows
archive alternative and the limits of that verification.

## Setup

These commands change the stored CLI configuration and affect every later `newrelic` command.

```bash
newrelic profile add \
  --profile default \
  --apiKey "$NEW_RELIC_API_KEY" \
  --accountId "$NEW_RELIC_ACCOUNT_ID" \
  --region US  # US, EU, JP, GOV, or FEDRAMP (alias for GOV)

newrelic profile default --profile default
```

## Sub-skills

| Sub-skill | Purpose |
|---|---|
| `apm/` | Performance triage — slow transactions, DB analysis, error rates |
| `nrql/` | NRQL queries and organization-scoped macros (create/get/list/update/delete) |
| `aimonitoring/` | AI/LLM telemetry, dataset/version inventory, record reads, approved CSV/JSON creation, and deletion |
| `deployments/` | Deployment markers and release tracking |
| `alerts/` | Read-only incident telemetry and entity alert severity |
| `infrastructure/` | Host metrics — CPU, memory, disk, processes |
| `diagnostics/` | CLI profile/connectivity validation, agent reporting, and approval-gated nrdiag suites |
| `iam/` | Identity and access administration — users, groups, roles, permissions, grants |

## Scripts

| Script | Purpose |
|---|---|
| `check-performance.sh` | Health check across all apps |
| `deployment-marker.sh` | Record a deployment event |
| `top-slow-transactions.sh` | Find the 10 slowest transactions |
| `error-report.sh` | Recent errors with messages and counts |

## License

MIT
