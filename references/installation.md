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
Dataset and dataset-version commands require CLI >=v0.117.0. The v0.117.4
packaging correction does not raise command minima or replace earlier workflow minima.

## Current Scoop check: v0.117.4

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
This satisfies the manifest's `bin: ["newrelic.exe"]` path. The checksum/layout
block is cleared for this manifest/archive pair only. Before using the Scoop route,
check the current manifest's exact URL, hash, and executable path against the
selected release; stop on missing or mismatched checksums. Never bypass checks.
No Scoop install or Windows execution was performed, so this is not an end-to-end
installation validation. The same v0.117.4 ZIP is the current manual Windows
x86_64 alternative; follow the checksum and version checks above.

## Historical Scoop failures (retained evidence)

Scoop uses the bucket's default branch, not a release tag. The official bucket's
[default-branch manifest reviewed on 2026-11-24](https://github.com/newrelic/newrelic-cli/blob/1e741dd170d59df6b356a68cc7f56a0a72c98194/newrelic-cli.json)
identifies **0.117.1**, but its SHA-256 still does not match the published Windows
archive. The tag commits below carry older manifests; that release-version lag is
not itself the checksum defect. That historical manifest bump did not fix the mismatch.

Each row names an immutable manifest revision and its selected Windows x86_64 ZIP.
The downloaded ZIP SHA-256 was independently recomputed and matches both that
release's official checksum manifest and GitHub asset digest, but not the Scoop hash:

| Manifest revision | Manifest version | Manifest SHA-256 | Published ZIP SHA-256 |
|---|---|---|---|
| [`05ba094109ac9db08c72c6e13f213ee8c58f0959`](https://github.com/newrelic/newrelic-cli/blob/05ba094109ac9db08c72c6e13f213ee8c58f0959/newrelic-cli.json) (v0.117.0 tag) | 0.116.4 | `3af5fd7185959f85b2780476429ab261c8df6d9b80e333087c28034a01fd4a7e` | `227993a3332e458e92f1f5eb569d051b0473a26b4b57e6f0c08b71d247e446e7` |
| [`68884ea61cd53b328e3bf391dc61995173ed8dd6`](https://github.com/newrelic/newrelic-cli/blob/68884ea61cd53b328e3bf391dc61995173ed8dd6/newrelic-cli.json) (v0.117.1 tag) | 0.117.0 | `dbe3ae9b440e15ae0f46715bf96828c520c4423307c133724f091162abf2d3c0` | `bebf021ebfa17a2119d510981c560abce7671bb96deb98ff85c6b7ceb316908d` |
| [`1e741dd170d59df6b356a68cc7f56a0a72c98194`](https://github.com/newrelic/newrelic-cli/blob/1e741dd170d59df6b356a68cc7f56a0a72c98194/newrelic-cli.json) (default branch at review) | 0.117.1 | `d91e109082cf7c1840a3b7839bbb0664ec75efc4fc66c033d4bf60ebb940b91c` | `65fed60b603b360a8b1ea547bd03e4c9a254a3b6d5016d7488eecdaef801e88d` |

These historical manifest/archive pairs remain unsuitable for Scoop; do not bypass
checksum verification. The current v0.117.4 check above supersedes the blanket
block, without changing these historical observations. A version bump alone is not proof.
These observations cover the three rows, not every historical or future manifest;
the cause of the mismatches has not been established.

The historical manual Windows x86_64 alternative recorded by the earlier review was:

https://github.com/newrelic/newrelic-cli/releases/download/v0.117.1/newrelic-cli_0.117.1_Windows_x86_64.zip

Its SHA-256 is the last row above; still apply the checksum and version checks at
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
with that older manifest. This is distinct from the verified current default branch.

## Scope of evidence

The checksum check detects corruption and manifest drift; it does **not authenticate
the release**. An attacker able to replace both the archive and its adjacent checksum
manifest can make them agree. These releases also publish detached signatures, but
this procedure has not verified a signing key, detached signature, or Windows
Authenticode certificate/signature; it makes no signature-verification claim.
Where authenticated origin is required, stop until a trusted signing identity and
verification procedure have been independently established.

The earlier [immutable source comparison](https://github.com/newrelic/newrelic-cli/compare/05ba094109ac9db08c72c6e13f213ee8c58f0959...68884ea61cd53b328e3bf391dc61995173ed8dd6)
and full-source verification of 574 Git blobs show changes only to CHANGELOG.md
and newrelic-cli.json. Runtime, commands, help, and dependencies are unchanged.
This refresh did not execute any release binary or installer. The Windows archive
checksum observations do not validate every OS artifact or establish installer
safety. Existing activation, diagnostic, security, and publication blockers remain
separate and unresolved. Raw verification evidence is retained outside this repository.

For this refresh, the [v0.117.3 to v0.117.4 source comparison](https://github.com/newrelic/newrelic-cli/compare/c8e84b586a4bd01d89a3cd0276d57a5a7f8315c0...b7366e95e11e33b3f7b861346a194134abd245e6)
and supplied verification of all 575 Git blobs identify seven changed leaves:
publishing documentation, two release workflows, `.goreleaser.yml`, `CHANGELOG.md`,
`newrelic-cli.json`, and `scripts/sign-windows.sh`. The
[post-build hook](https://github.com/newrelic/newrelic-cli/blob/b7366e95e11e33b3f7b861346a194134abd245e6/.goreleaser.yml)
moves Windows signing before archive/checksum/signature/Scoop generation and the
release workflow removes later repackaging. This explains the intended correction;
the downloaded-byte checks above establish only the observed integrity and layout.
Command source and dependencies are unchanged in this comparison, so no new help
capture was needed. No all-OS, S3, installer, or signature-verification claim follows.
Inherited activation, alert-write, diagnostic, security, CI privacy, publication,
and other installation blockers remain unchanged and unresolved.
