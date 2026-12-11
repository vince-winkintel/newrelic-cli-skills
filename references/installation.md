# CLI installation and checksum verification

Use an explicit release from the [official release list](https://github.com/newrelic/newrelic-cli/releases).
Download its archive for your OS/architecture and its official checksum manifest.
Compute SHA-256 locally (PowerShell: `Get-FileHash -Algorithm SHA256 <archive>`;
macOS: `shasum -a 256 <archive>`; Linux: `sha256sum <archive>`). Compare against the
entry for that exact filename in the same release's manifest. Compare hexadecimal
hashes case-insensitively: PowerShell prints uppercase, while these manifests use
lowercase. If absent or different, stop. Never skip or disable checksum checks.
Only after a match, extract the archive, place `newrelic` (`newrelic.exe` on Windows)
on `PATH`, and run `newrelic --version`.
Confirm the selected release before configuring credentials or using commands.
Dataset search, version listing, and deletion require CLI >=v0.117.0; record reads
and CSV creation require >=v0.117.7, and JSON creation >=v0.117.8. See the
[dataset reference](../aimonitoring/references/datasets.md). The v0.117.4
packaging correction does not raise command minima or replace earlier workflow minima.

## Supported installation routes

Upstream [installation guidance](https://github.com/newrelic/newrelic-cli/blob/607819c84ccc0d75f2a28680811a3aed778d126f/README.md#installation--upgrades)
states that Snap is no longer published: its last release was **0.68.7 (May 2023)**
and existing Snap installations receive no updates. For Linux Snap users, the
documented replacement here is the checksum-verified official Linux release-archive
route at the top of this reference. Upstream instructs operators to run
`sudo snap remove newrelic-cli` before reinstalling; treat removal and installation
as operator actions requiring authorization, not commands to execute automatically.
After migration, check `command -v newrelic` and `newrelic --version`; stop if the
shell still selects `/snap/bin/newrelic` or reports the old version. This is
upstream-attributed migration guidance, not a local test of Snap or any installer.

This skill documents Homebrew on macOS, verification-gated Scoop on Windows
x86_64, and explicit official release archives. Upstream also lists automated
installers, Chocolatey, and an MSI; listing them does not validate their safety or
authorize their execution. Existing installation, signature, and publication
blockers remain in force.

## Current Scoop selection

The v0.117.8 [tag manifest](https://github.com/newrelic/newrelic-cli/blob/523952f7e10a378e8d98f114683455ba6cfd301f/newrelic-cli.json)
selects **0.117.7**, `newrelic-cli_0.117.7_Windows_x86_64.zip`, root
`newrelic.exe`, and SHA-256
`b85c2fc519ec8fee7ca78e909a791d6c33a4b7e78332b2b43c813e81d0d35934`.
This 2026-12-10 source observation is not a current default-branch lookup or an
archive-byte, layout, checksum-manifest, or signature validation. Use the actual
selected bucket manifest and full verification procedure below. The following
2026-12-08 observations are historical and retain their original provenance.

On 2026-12-08, the official default branch resolved to
[`b2c91ac9b18f91d7da17807960015be9538b86b1`](https://github.com/newrelic/newrelic-cli/blob/b2c91ac9b18f91d7da17807960015be9538b86b1/newrelic-cli.json),
with the same revision on readback. Its manifest selects **0.117.6**, the official
`newrelic-cli_0.117.6_Windows_x86_64.zip`, root `newrelic.exe`, and SHA-256
`d67473f35aa1d0dbb089796fc47f90299da3ac16453fbc6bf791810af3316d2f`.
On 2026-12-08, the [GitHub v0.117.6 release asset metadata](https://api.github.com/repos/newrelic/newrelic-cli/releases/tags/v0.117.6)
for that filename reports asset ID `849715688`, 8,725,091 bytes, and digest
`sha256:d67473f35aa1d0dbb089796fc47f90299da3ac16453fbc6bf791810af3316d2f`,
matching the manifest hash. This is metadata agreement, not downloaded-byte,
release-checksum-file, ZIP-layout, or signature validation.

The [release-tag manifest](https://github.com/newrelic/newrelic-cli/blob/607819c84ccc0d75f2a28680811a3aed778d126f/newrelic-cli.json)
selects **0.117.5**, the official `newrelic-cli_0.117.5_Windows_x86_64.zip`,
root `newrelic.exe`, and SHA-256
`07490f0476c904048b3b9b83c403b1bb2bf4c881ddc8ddfadaaf8e689b0959dd`.
That hash matches the [GitHub v0.117.5 release asset metadata](https://api.github.com/repos/newrelic/newrelic-cli/releases/tags/v0.117.5)
inspected on 2026-12-08 (asset ID `845031405`). Metadata agreement alone does not
verify downloaded bytes, the release checksum file, ZIP layout, or signatures.
Neither newer archive was downloaded or executed for these observations.
Scoop uses the actual bucket selection; a release tag is not proof of its current
pin. Apply the full procedure below to the selected pair before installation.

## Dated archive validation: v0.117.4 (2026-12-02)

Scoop uses the bucket's default branch. On 2026-12-02, `main` resolved to
[`f87a3db6d28071261fb539c7dc037a757585e585`](https://github.com/newrelic/newrelic-cli/blob/f87a3db6d28071261fb539c7dc037a757585e585/newrelic-cli.json)
and a second read returned the same revision. That manifest selects **0.117.4** and
[`newrelic-cli_0.117.4_Windows_x86_64.zip`](https://github.com/newrelic/newrelic-cli/releases/download/v0.117.4/newrelic-cli_0.117.4_Windows_x86_64.zip).
The downloaded 8,692,931-byte archive has SHA-256:

`dc7a7ae53b295d7672148ca8ed2ce8bef1993c38cf380598df14a8b8de9eff35`

This matches the pinned Scoop hash, the exact filename entry in both official
[`newrelic-cli_0.117.4_checksums.txt`](https://github.com/newrelic/newrelic-cli/releases/download/v0.117.4/newrelic-cli_0.117.4_checksums.txt)
and [`checksums_sha256.txt`](https://github.com/newrelic/newrelic-cli/releases/download/v0.117.4/checksums_sha256.txt),
and the [GitHub release asset metadata](https://api.github.com/repos/newrelic/newrelic-cli/releases/tags/v0.117.4)
(asset ID `821840281`). Release assets can be replaced; the recorded digest identifies
the checked bytes, while the manifest link pins an immutable source revision.

The complete ZIP member list is `CHANGELOG.md`, `LICENSE`, `README.md`, and
`newrelic.exe`, all at the root, with no extra members; all member CRC checks passed.
This satisfies the manifest's `bin: ["newrelic.exe"]` path. The earlier checksum
block is cleared, and layout checked, for this manifest/archive pair only. Before using the Scoop route,
check the current manifest's exact URL, hash, and executable path against the
selected release; stop if any URL, hash, or executable path is missing or mismatched.
Never bypass checks.
No Scoop install or Windows execution was performed, so this is not an end-to-end
installation validation. The same v0.117.4 ZIP is a dated, verified manual Windows
x86_64 alternative; follow the checksum and version checks above.

## Scoop verification procedure (Windows x86_64)

Scoop is permitted only after these checks, using an already installed Scoop client.
These are operator instructions, not a claim that a Scoop installation was tested.

1. Add the official bucket if it is absent, then inspect the configured sources:

   ```powershell
   scoop bucket add newrelic-cli https://github.com/newrelic/newrelic-cli.git
   scoop bucket list
   ```

   If the bucket already exists, do not assume the add command replaced its source.
   Require the `newrelic-cli` bucket's source to be the official repository above;
   stop if it differs. Complete any intended Scoop/bucket updates before reviewing
   the manifest, and do not update or edit the bucket between verification and install.

2. Read the actual local bucket manifest, rather than a release tag's older copy:

   ```powershell
   scoop cat newrelic-cli/newrelic-cli
   ```

   This displays that bucket's `newrelic-cli.json` (normally under
   `$HOME\scoop\buckets\newrelic-cli\`; a custom Scoop root changes the prefix).
   Record `version`, `architecture.64bit.url`, `architecture.64bit.hash`, and
   `architecture.64bit.bin`.
   The URL must name that exact version's Windows x86_64 ZIP under the official
   `https://github.com/newrelic/newrelic-cli/releases/download/v<VERSION>/` path.
   Require root `bin: ["newrelic.exe"]` and verify the selected URL and SHA-256
   using step 3 for every installation selection. The only recorded byte/layout
   success is the dated v0.117.4 pair; it is not transferable. Every other
   selection, including v0.117.6, requires the same fresh full check, not merely
   agreement with the metadata observations above.

3. Download the exact selected ZIP and the same release's official checksum manifest.
   Compute SHA-256 as described above and require a three-way match with the
   selected manifest hash and the checksum entry for the exact filename. List the
   ZIP members and verify its executable path matches `bin`; do not execute it to
   discover its layout. Stop if the URL, checksum entry, hash, or executable path is
   absent or mismatched. Never pass `--skip-hash-check` or its short form `-s`.

4. Only after verification, install from that explicit bucket, using the reviewed
   64-bit selection and suppressing Scoop's automatic pre-install update:

   ```powershell
   scoop install newrelic-cli/newrelic-cli --arch 64bit --no-update-scoop
   newrelic --version
   ```

   Confirm the reported version before configuring credentials. If Scoop reports
   the app is already installed, stop and inspect its source/version rather than
   treating the no-op as installation of the reviewed bytes. Updating an existing
   installation requires its own fresh selection/verification step.

The bucket-add command follows the [pinned upstream instructions](https://github.com/newrelic/newrelic-cli/blob/b7366e95e11e33b3f7b861346a194134abd245e6/README.md#windows).
The qualified app name avoids another bucket's same-named app. Scoop's
[manifest lookup](https://github.com/ScoopInstaller/Scoop/blob/e6aa3b366bdee8ed138c1e0f7b85192ebdd35d0f/lib/manifest.ps1)
and [install options](https://github.com/ScoopInstaller/Scoop/blob/e6aa3b366bdee8ed138c1e0f7b85192ebdd35d0f/libexec/scoop-install.ps1)
establish those selection and no-update flags. Do not confuse `--no-update-scoop`
with disabling hash checks: hash validation remains required.

## Historical Scoop failures (retained evidence)

Scoop uses the bucket's default branch, not a release tag. The official bucket's
[default-branch manifest reviewed on 2026-11-24](https://github.com/newrelic/newrelic-cli/blob/1e741dd170d59df6b356a68cc7f56a0a72c98194/newrelic-cli.json)
identifies **0.117.1**, but its SHA-256 still does not match the published Windows
archive. The tag commits below carry older manifests; that release-version lag is
not itself the checksum defect. That historical manifest bump did not fix the mismatch.

Each row names an immutable manifest revision and its selected Windows x86_64 ZIP.
The downloaded ZIP SHA-256 was independently recomputed and matches both that
release's official checksum manifest and GitHub asset digest, but not the Scoop hash.
The three ZIPs were also inspected on 2026-12-02: each contains only
`dist/newrelic_windows_amd64_v1/newrelic.exe`, with no root `newrelic.exe`.
All member CRC checks passed. Each manifest expects `bin: ["newrelic.exe"]`, so
these pairs fail Scoop's executable layout as well as its hash check:

| Manifest revision | Manifest version | Manifest SHA-256 | Published ZIP SHA-256 |
|---|---|---|---|
| [`05ba094109ac9db08c72c6e13f213ee8c58f0959`](https://github.com/newrelic/newrelic-cli/blob/05ba094109ac9db08c72c6e13f213ee8c58f0959/newrelic-cli.json) (v0.117.0 tag) | 0.116.4 | `3af5fd7185959f85b2780476429ab261c8df6d9b80e333087c28034a01fd4a7e` | `227993a3332e458e92f1f5eb569d051b0473a26b4b57e6f0c08b71d247e446e7` |
| [`68884ea61cd53b328e3bf391dc61995173ed8dd6`](https://github.com/newrelic/newrelic-cli/blob/68884ea61cd53b328e3bf391dc61995173ed8dd6/newrelic-cli.json) (v0.117.1 tag) | 0.117.0 | `dbe3ae9b440e15ae0f46715bf96828c520c4423307c133724f091162abf2d3c0` | `bebf021ebfa17a2119d510981c560abce7671bb96deb98ff85c6b7ceb316908d` |
| [`1e741dd170d59df6b356a68cc7f56a0a72c98194`](https://github.com/newrelic/newrelic-cli/blob/1e741dd170d59df6b356a68cc7f56a0a72c98194/newrelic-cli.json) (default branch at review) | 0.117.1 | `d91e109082cf7c1840a3b7839bbb0664ec75efc4fc66c033d4bf60ebb940b91c` | `65fed60b603b360a8b1ea547bd03e4c9a254a3b6d5016d7488eecdaef801e88d` |

These historical manifest/archive pairs remain unsuitable for Scoop; do not bypass
checksum verification. The dated v0.117.4 check above cleared the block only for that pair,
without changing these historical observations or validating newer selections. A version bump alone is not proof.
These observations cover the three rows, not every historical or future manifest;
the cause was not established by this repository's original byte checks. Upstream
[commit 87db69d70f90d62596e25e5ad38cb4b295af65b6](https://github.com/newrelic/newrelic-cli/commit/87db69d70f90d62596e25e5ad38cb4b295af65b6)
identifies post-goreleaser Windows signing/repacking as the cause and moves signing
before archive/hash/signature/Scoop generation. That is upstream's stated cause,
not an independent reproduction of each historical publishing run.

The historical manual Windows x86_64 alternative recorded by the earlier review was:

https://github.com/newrelic/newrelic-cli/releases/download/v0.117.1/newrelic-cli_0.117.1_Windows_x86_64.zip

Its SHA-256 is the last row above. Its only executable is nested at
`dist/newrelic_windows_amd64_v1/newrelic.exe`; after checksum verification, locate
that file inside the extracted tree before placing it on `PATH`, rather than
expecting a root executable. Still apply the checksum and version checks at
the top of this reference. The previously verified
[v0.117.0 archive](https://github.com/newrelic/newrelic-cli/releases/download/v0.117.0/newrelic-cli_0.117.0_Windows_x86_64.zip)
is the middle row, not a v0.117.1 binary.

The v0.117.4 tag's own
[`b7366e95e11e33b3f7b861346a194134abd245e6` manifest](https://github.com/newrelic/newrelic-cli/blob/b7366e95e11e33b3f7b861346a194134abd245e6/newrelic-cli.json)
still selects **0.117.3**, with Scoop hash
`62be2f97ae156b93743d856e6ce2924c25dd6758bec1df59cd49e27e97b63bb1`.
The exact [v0.117.3 ZIP](https://github.com/newrelic/newrelic-cli/releases/download/v0.117.3/newrelic-cli_0.117.3_Windows_x86_64.zip)
downloaded on 2026-12-02 instead hashes to
`bb99dcf6607e01f4f593de26668e9adbbcfe06e16b91aca4a618e66f37f17cb3`,
matching both official release checksum files and GitHub asset digest (asset ID
`816661773`). Its sole member is `dist/newrelic_windows_amd64_v1/newrelic.exe`;
there is no root `newrelic.exe`. Both the checksum and executable path disagree
with that older manifest. This is distinct from the default-branch pair verified on 2026-12-02.

## Scope of evidence

The checksum check detects corruption and manifest drift; it does **not authenticate
the release**. An attacker able to replace both the archive and its adjacent checksum
manifest can make them agree. These releases also publish detached signatures, but
this procedure has not verified a signing key, detached signature, or Windows
Authenticode certificate/signature; it makes no signature-verification claim.
Where authenticated origin is required, stop until a trusted signing identity and
verification procedure have been independently established.

The 1.0.13 refresh's [v0.117.0 to v0.117.1 immutable source comparison](https://github.com/newrelic/newrelic-cli/compare/05ba094109ac9db08c72c6e13f213ee8c58f0959...68884ea61cd53b328e3bf391dc61995173ed8dd6)
and full-source verification of 574 Git blobs show changes only to CHANGELOG.md
and newrelic-cli.json. Runtime, commands, help, and dependencies are unchanged.
That refresh did not execute any release binary or installer. The Windows archive
checksum observations do not validate every OS artifact or establish installer
safety. Existing activation, diagnostic, security, and publication blockers remain
separate and unresolved. Raw verification evidence is retained outside this repository.

The 1.0.14 refresh evaluated the complete [v0.117.1 to v0.117.4 range](https://github.com/newrelic/newrelic-cli/compare/68884ea61cd53b328e3bf391dc61995173ed8dd6...b7366e95e11e33b3f7b861346a194134abd245e6),
covering 10 commits and 18 changed paths since the previously reviewed release:

- [v0.117.2](https://github.com/newrelic/newrelic-cli/compare/68884ea61cd53b328e3bf391dc61995173ed8dd6...9af3c862da34eeef7287d1761ed0dad9326b97b5)
  changes E2E/cleanup CI to the maintained deployer image, plus changelog/Scoop maintenance.
- [v0.117.3](https://github.com/newrelic/newrelic-cli/compare/9af3c862da34eeef7287d1761ed0dad9326b97b5...c8e84b586a4bd01d89a3cd0276d57a5a7f8315c0)
  updates Go 1.26.9 to 1.26.11, runtime gojq 0.12.16 to 0.12.20, x/exp and indirect
  dependencies, build-tool dependencies, and CI scan/checkout actions. The
  [runtime module](https://github.com/newrelic/newrelic-cli/blob/c8e84b586a4bd01d89a3cd0276d57a5a7f8315c0/go.mod)
  and [build-tool module](https://github.com/newrelic/newrelic-cli/blob/c8e84b586a4bd01d89a3cd0276d57a5a7f8315c0/tools/go.mod)
  distinguish these: OpenTelemetry's updates to 1.47.0 are in the latter, not the
  CLI runtime module.

The separately scoped [v0.117.3 to v0.117.4 source comparison](https://github.com/newrelic/newrelic-cli/compare/c8e84b586a4bd01d89a3cd0276d57a5a7f8315c0...b7366e95e11e33b3f7b861346a194134abd245e6)
and supplied verification of all 575 Git blobs identify seven changed leaves:
publishing documentation, two release workflows, `.goreleaser.yml`, `CHANGELOG.md`,
`newrelic-cli.json`, and `scripts/sign-windows.sh`. The
[post-build hook](https://github.com/newrelic/newrelic-cli/blob/b7366e95e11e33b3f7b861346a194134abd245e6/.goreleaser.yml)
moves Windows signing before archive/checksum/signature/Scoop generation and the
release workflow removes later repackaging. This explains the intended correction;
the downloaded-byte checks above establish only the observed integrity and layout.
Dependencies are unchanged only in this last hop. Across the cumulative range,
`cmd/`, `internal/`, and `docs/cli/` sources are unchanged; no new command minima
were identified. No new help was captured, and existing captures retain their
original provenance. Source review does not prove byte-identical current help or
unchanged dependency-driven runtime behavior. No all-OS, S3, installer, or
signature-verification claim follows. Existing activation, diagnostic, security,
and publication blockers remain separate and unresolved. These documentation
corrections are not security, publication, or installation clearance.

The 1.0.15 refresh evaluates the complete [v0.117.4 to v0.117.6 range](https://github.com/newrelic/newrelic-cli/compare/b7366e95e11e33b3f7b861346a194134abd245e6...607819c84ccc0d75f2a28680811a3aed778d126f),
covering eight commits and 28 changed paths since the previously reviewed release:

- [v0.117.4 to v0.117.5](https://github.com/newrelic/newrelic-cli/compare/b7366e95e11e33b3f7b861346a194134abd245e6...b9e9770fbfdbdfe405fd5ffa2c7357a3ef6a9485)
  covers three commits and 25 paths. The [recipe build](https://github.com/newrelic/newrelic-cli/blob/b9e9770fbfdbdfe405fd5ffa2c7357a3ef6a9485/build/recipes.mk)
  now downloads `recipes.zip` from S3 but checks it against the same-version
  open-install-library GitHub Release's `recipes.zip.sha256`, failing closed if
  that checksum is unavailable, empty, or mismatched. This supersedes the 1.0.12
  audit's observation that an unavailable recipe checksum was skipped. The
  version-pointer lookup is cached and format-checked, and downloads gain
  timeouts/retries. [Release orchestration](https://github.com/newrelic/newrelic-cli/blob/b9e9770fbfdbdfe405fd5ffa2c7357a3ef6a9485/.github/workflows/release-orchestrate.yml)
  preflights the recipe build before tagging. Release tools and external workflow
  actions are pinned; Renovate retains deliberate `@main` references to this
  repository's own reusable workflows. Publishing/README, changelog, and Scoop
  updates are build/release maintenance, not a new skill installation workflow.
- [v0.117.5 to v0.117.6](https://github.com/newrelic/newrelic-cli/compare/b9e9770fbfdbdfe405fd5ffa2c7357a3ef6a9485...607819c84ccc0d75f2a28680811a3aed778d126f)
  covers five commits and six paths; supplied full-source verification covers
  573 Git blobs at v0.117.6. The [Dockerfile](https://github.com/newrelic/newrelic-cli/blob/607819c84ccc0d75f2a28680811a3aed778d126f/build/package/Dockerfile)
  changes Alpine 3.24 to 3.25.0, the README retires Snap, two already-retired
  workflows are deleted, and changelog/Scoop metadata advances. The Docker base
  change alone does not establish runtime compatibility or security.

Across this cumulative range, `cmd/`, `internal/`, `docs/cli/`, and module
dependency files are unchanged; no new command minima were identified. Historical
help captures retain their original provenance, with no current-help equality
claim. The 1.0.15 refresh and review follow-up inspected source and release asset
metadata only: no release binary, installer, build, recipe download, or release
automation was executed, and neither v0.117.5 nor v0.117.6 archive was downloaded.
Source and metadata checks do not extend the dated v0.117.4 byte/layout result,
verify signatures, or clear existing activation, diagnostic, installation,
security, or publication blockers.

## Source review through v0.117.8 (2026-12-10)

The 1.0.16 refresh covers [v0.117.6 through v0.117.8](https://github.com/newrelic/newrelic-cli/compare/607819c84ccc0d75f2a28680811a3aed778d126f...523952f7e10a378e8d98f114683455ba6cfd301f):
seven commits and nine changed paths. v0.117.7 adds dataset record reads and CSV
creation; v0.117.8 adds JSON creation. The [dataset reference](../aimonitoring/references/datasets.md#source-refresh-through-v01178)
records immutable implementation/test links and the distinct feature minima.
The other changes are the upstream AI Monitoring README, changelog, and Scoop
manifest. Dependencies and other command implementations are unchanged in this
range. No upstream code or binary was executed. Retained help captures and original
provenance are historical; no current-help equality or new binary-capture claim is
made. The dated archive checks above do not validate either new release.
