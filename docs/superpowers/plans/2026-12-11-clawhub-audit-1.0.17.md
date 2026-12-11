# ClawHub Audit Remediation (1.0.17) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Ship `newrelic-cli-skills` 1.0.17 with the documentation and metadata changes that clear or reduce the 11 ClawHub audit findings reported for 1.0.15.

**Architecture:** This is a documentation and metadata release; no helper script changes. A new guard script, `tests/audit-guard-test.sh`, encodes each audit finding as a named check and is written first so every later task has a failing check to turn green. Historical provenance moves to a new `docs/` tree that is excluded from the published package.

**Tech Stack:** Markdown, YAML frontmatter, Bash (guard script in the style of `tests/deployment-marker-test.sh`), `git`, `jq`, `npx skills`.

**Spec:** https://github.com/vince-winkintel/newrelic-cli-skills/issues/25 (read with `gh issue view 25`). Audit source: https://clawhub.ai/vince-winkintel/skills/newrelic-cli-skills/security-audit

## Global Constraints

- Target version is `1.0.17`, set in root `SKILL.md` frontmatter `version:` and line 1 of `VERSION`.
- No behavior change to anything in `scripts/`. `tests/deployment-marker-test.sh` must still pass untouched.
- The published package is the `git archive` file set. `git archive HEAD` currently yields 20 files, which matches the audit's "20 components". Files are excluded from the package with `export-ignore` in `.gitattributes`. `README.md` is already excluded.
- Content removed from packaged files is moved verbatim to `docs/`, never deleted. Packaged files must not link into `docs/`.
- The literal string `sudo` must not appear in any tracked file outside `docs/`.
- Take every `newrelic` command spelling from the existing module files. Do not invent or "correct" commands or flags.
- Commit messages and the PR body carry no Claude or Anthropic attribution lines and no `Co-Authored-By` trailer.
- Work on branch `security/clawhub-audit-1.0.17`. Do not commit to `main`.

## Review Focus

1. **Guard scans nothing.** If export-ignore detection is wrong, every check passes vacuously. `check_package_manifest` asserts the packaged set has at least 15 files and contains `SKILL.md` (Task 1).
2. **Broken anchors after section removal.** `README.md` and `SKILL.md` link to `installation.md#current-scoop-selection` and `#supported-installation-routes`. `check_links` resolves every local link and anchor (Task 1, exercised in Tasks 4 to 6).
3. **Moved content silently lost or altered.** Each move task ends with a `diff` between the removed lines from `git show main:<file>` and the new `docs/` file (Tasks 4, 5, 6, 7).
4. **Frontmatter no longer parses.** `npx skills add . --list` must list exactly one skill named `newrelic-cli-skills` after the frontmatter rewrite (Task 2).
5. **Description too narrow to trigger.** The new description must still contain `NRQL` and `newrelic CLI` so legitimate requests activate it; `check_description_scoped` asserts both (Task 2).

Two things no local test can prove: whether SkillSpector reads `allowed-tools` as tool scope, and what the 1.0.17 audit will say. Both are recorded on the issue after publishing (Task 7).

## File Structure

| File | Change |
|---|---|
| `tests/audit-guard-test.sh` | Create. One function per audit finding. |
| `.gitattributes` | Add `docs/** export-ignore`. |
| `docs/provenance/installation-evidence.md` | Create. Dated Scoop and archive evidence moved from `references/installation.md`. |
| `docs/provenance/datasets-provenance.md` | Create. Provenance moved from `aimonitoring/references/datasets.md`. |
| `docs/CHANGELOG.md` | Create. Release entries 1.0.16 and earlier moved from `VERSION`. |
| `nrql/references/macros.md` | Create. Macro guidance moved from `nrql/SKILL.md`. Packaged. |
| `SKILL.md` | Frontmatter rewrite, new "Write operations" section, shorter setup. |
| `diagnostics/SKILL.md` | Gated "Profile Management" section. |
| `references/installation.md` | Reduced to procedure and limits. |
| `aimonitoring/references/datasets.md`, `aimonitoring/SKILL.md` | New "Output bounds" section; provenance removed. |
| `nrql/SKILL.md` | Macro section replaced by a pointer. |
| `README.md` | Scoped wording, no `sudo`, quoted variables, fixed links. |
| `VERSION` | `1.0.17` and only the current entry. |

---

### Task 1: Branch, package exclusion, and audit guard

**Files:**
- Create: `tests/audit-guard-test.sh`
- Modify: `.gitattributes`

**Interfaces:**
- Produces: `tests/audit-guard-test.sh [check_name ...]`. With no arguments it runs every check. Each check prints `PASS <name>` or `FAIL <name>: <reason>`. Exit status is 0 only if every selected check passes. Later tasks call it with the check names listed below.

- [ ] **Step 1: Create the branch**

```bash
git switch -c security/clawhub-audit-1.0.17
```

- [ ] **Step 2: Exclude `docs/` from the package**

Append to `.gitattributes`:

```
docs/** export-ignore
```

- [ ] **Step 3: Write `tests/audit-guard-test.sh`**

Follow `tests/deployment-marker-test.sh` for the header (`#!/bin/bash`, `set -eu`, `REPO_ROOT` resolution). Run from `REPO_ROOT`. Two file-set helpers:

```bash
# Tracked and untracked-but-not-ignored files, one per line.
all_files() { git ls-files --cached --others --exclude-standard; }

# all_files minus anything with export-ignore set: the published package.
packaged_files() {
  all_files | while IFS= read -r f; do
    [ "$(git check-attr export-ignore -- "$f" | awk '{print $NF}')" = "set" ] || printf '%s\n' "$f"
  done
}

# Text between the first two '---' lines of SKILL.md.
frontmatter() { awk 'NR==1{next} /^---$/{exit} {print}' SKILL.md; }
```

Checks, with their assertions:

| Check | Assertion |
|---|---|
| `check_package_manifest` | `packaged_files` has at least 15 lines, contains `SKILL.md`, contains no path starting `docs/`, and does not contain `README.md`. |
| `check_no_sudo` | `grep -n 'sudo'` over `all_files` excluding `docs/` and `tests/audit-guard-test.sh` finds nothing. |
| `check_no_transmission_urls` | `grep -nE 'api\.github\.com\|/releases/download/'` over `packaged_files` (excluding the guard) finds nothing. |
| `check_description_scoped` | The frontmatter contains each of: `Use only when the user explicitly names New Relic, NRQL, or the newrelic CLI.`, `Do not use for generic questions`, `NRQL`, `newrelic CLI`. It does not contain `Use when user asks about`. Compare after joining the folded YAML lines with single spaces. |
| `check_tool_scope_declared` | The frontmatter has a line matching `^allowed-tools: .*Bash\(newrelic:\*\)`. |
| `check_purpose_short` | The `purpose:` block (lines after `purpose: >` up to `requires:`) is at most 900 bytes. |
| `check_write_gate_section` | `SKILL.md` has a line exactly `## Write operations`, and the body contains `There is no automation or batch bypass.` |
| `check_profile_writes_confined` | Among `packaged_files`, `grep -lE 'newrelic profile (add\|default\|delete)'` returns only `diagnostics/SKILL.md`, and that file contains `Persistent configuration change`. |
| `check_api_key_quoted` | `grep -nE -- '--(apiKey\|accountId) \$'` over `all_files` excluding `docs/` and the guard finds nothing. |
| `check_output_bounds` | `aimonitoring/references/datasets.md` has a line exactly `## Output bounds` and contains `.[:20]`. |
| `check_macros_split` | `nrql/references/macros.md` exists; `nrql/SKILL.md` contains `references/macros.md`; `grep -ci 'macro' nrql/SKILL.md` is at most 6. |
| `check_no_vague_blockers` | `grep -ni 'blockers'` over `packaged_files` (excluding the guard) finds nothing. |
| `check_size_budgets` | Byte sizes: `SKILL.md` ≤ 10900 (its size today, so it must not grow), `references/installation.md` ≤ 8000, `aimonitoring/references/datasets.md` ≤ 25500, `VERSION` ≤ 3000. |
| `check_version` | Line 1 of `VERSION` is `1.0.17` and the frontmatter has `version: 1.0.17`. |
| `check_links` | For every Markdown link `](target)` in `packaged_files` plus `README.md` whose target is not `http(s):` or `mailto:`: the file part resolves relative to the linking file and exists; it is not under `docs/`; if there is a `#anchor`, the target file has a heading whose GitHub slug equals it (lowercase, drop every character that is not alphanumeric, space, hyphen or underscore, then spaces to hyphens). Skip links inside fenced code blocks. |

- [ ] **Step 4: Run the guard on the unmodified tree**

Run: `bash tests/audit-guard-test.sh`

Expected: exit 1. `PASS` for `check_package_manifest` and `check_links`. `FAIL` for the other 13 checks. A check that passes here without being listed is not detecting its finding; fix the check before continuing. If `check_links` fails, it has found a link that is already broken on `main`: note it and fix it in the task that owns that file.

- [ ] **Step 5: Confirm the existing test is unaffected**

Run: `bash tests/deployment-marker-test.sh`
Expected: exit 0.

- [ ] **Step 6: Commit**

```bash
git add .gitattributes tests/audit-guard-test.sh docs/superpowers/plans/2026-12-11-clawhub-audit-1.0.17.md
git commit -m "test: add ClawHub audit guard and exclude docs from package"
```

---

### Task 2: Activation scope, tool scope, and a single write gate

Covers issue sections 1, 5 and 6.

**Files:**
- Modify: `SKILL.md` (frontmatter lines 1-73, decision tree lines 77-86, new section before `## Common One-Liners`)
- Modify: `README.md:3-14`

**Interfaces:**
- Consumes: guard checks `check_description_scoped`, `check_tool_scope_declared`, `check_purpose_short`, `check_write_gate_section`.
- Produces: the heading `## Write operations` in `SKILL.md` (anchor `#write-operations`), which Tasks 3, 5 and 6 link to.

- [ ] **Step 1: Confirm the four checks fail**

Run: `bash tests/audit-guard-test.sh check_description_scoped check_tool_scope_declared check_purpose_short check_write_gate_section`
Expected: four `FAIL` lines.

- [ ] **Step 2: Replace `description` and add `allowed-tools`**

Exact copy:

```yaml
description: >
  New Relic observability and administration through the newrelic CLI: NRQL queries
  and organization-scoped macros, AI Monitoring telemetry and datasets, APM triage,
  deployment markers, read-only alert and incident inspection, infrastructure
  metrics, agent diagnostics, and identity/access administration.
  Use only when the user explicitly names New Relic, NRQL, or the newrelic CLI.
  Do not use for generic questions about errors, performance, deployments, users,
  roles, or permissions that do not name New Relic.
allowed-tools: Bash(newrelic:*) Bash(jq:*) Bash(scripts/*:*)
```

`allowed-tools` goes at the top level, directly after `description`.

- [ ] **Step 3: Replace `metadata.openclaw.purpose`**

Exact copy:

```yaml
    purpose: >
      Reads New Relic data through the newrelic CLI: APM metrics, NRQL results, AI
      Monitoring events and dataset records (which may contain prompt and response
      content), incidents, entity alert severity, infrastructure metrics, and IAM
      inventory. Writes are limited to deployment markers, organization-scoped NRQL
      macros, AI Monitoring datasets and versions, IAM users, groups and grants, CLI
      profiles, and diagnostics that emit telemetry or download and run nrdiag.
      Every write requires the user's explicit confirmation of the exact target in
      the current conversation; see "Write operations" in SKILL.md. Never uses
      elevated privileges. Network access is to New Relic endpoints through the
      newrelic binary only.
```

Leave `requires.env`, `requires.binaries` and `tags` as they are. In `requires.notes`, keep the lines about key type, account ID, CLI version minima and role requirements.

- [ ] **Step 4: Add the `## Write operations` section to the `SKILL.md` body**

Place it between `## Setup & Auth` and `## Common One-Liners`. Opening paragraph, exact copy:

> No command in this table runs until the user has confirmed, in the current conversation, the exact target of that command: IDs, names, account, and region. Confirmation for one target does not cover another. There is no automation or batch bypass. After each write, read the target back and report what changed. This skill never runs commands with elevated privileges (root or administrator); installing or removing software is an operator action.

Then one table with columns `Operation | Module | Reversible | Confirm before running`. One row per write operation, with the command spelling copied from the module named:

| Operation | Module | Reversible |
|---|---|---|
| Deployment marker create | `deployments/SKILL.md` | No |
| Macro create, update | `nrql/references/macros.md` | Yes |
| Macro delete | `nrql/references/macros.md` | No |
| Dataset create and upload (CSV, JSON) | `aimonitoring/references/datasets.md` | By deletion only |
| Dataset delete (cascades to all versions) | same | No |
| Dataset version delete (last version also deletes the dataset) | same | No |
| User and group create, update, delete; membership changes | `iam/SKILL.md` | Varies |
| Access grant create, revoke | `iam/SKILL.md` | Yes |
| Profile add, default, delete | `diagnostics/SKILL.md` | Yes |
| Diagnose validate (writes tracer telemetry with hostname) | `diagnostics/SKILL.md` | No |
| Diagnose run (downloads and executes nrdiag; upload needs separate approval) | `diagnostics/SKILL.md` | No |

The "Confirm before running" cell names what the user must confirm for that row (for example "exact dataset ID and cascade scope"). The detailed safeguards already in each module stay where they are; this section only links to them.

- [ ] **Step 5: Scope the routing text**

In the decision tree (`SKILL.md:77-86`), add one line above the list: `Use this skill only for New Relic. If the request does not name New Relic, NRQL, or the newrelic CLI, stop.` Change the last entry to `**New Relic users, groups, roles, permissions, or access grants?**`. In `README.md`, change the IAM bullet (line 14) to begin `**New Relic identity and access management**` and add after the feature list: `The skill activates only for requests that name New Relic, NRQL, or the newrelic CLI.`

- [ ] **Step 6: Verify**

Run: `bash tests/audit-guard-test.sh check_description_scoped check_tool_scope_declared check_purpose_short check_write_gate_section check_links`
Expected: five `PASS` lines.

Run: `npx skills add . --list`
Expected: exactly one skill listed, named `newrelic-cli-skills`, with the new description. If the tool rejects `allowed-tools`, stop and report; do not remove the field without a decision.

- [ ] **Step 7: Commit**

```bash
git add SKILL.md README.md
git commit -m "security: scope activation to New Relic and declare tool scope and write gate"
```

---

### Task 3: Gate persistent profile changes

Covers issue section 2.

**Files:**
- Modify: `diagnostics/SKILL.md:142-168` (`## Profile Management`)
- Modify: `SKILL.md:118-141` (setup code block and following paragraph)
- Modify: `README.md:81-91` (`## Setup`)

**Interfaces:**
- Consumes: `SKILL.md#write-operations` from Task 2; guard checks `check_profile_writes_confined`, `check_api_key_quoted`.

- [ ] **Step 1: Confirm the checks fail**

Run: `bash tests/audit-guard-test.sh check_profile_writes_confined check_api_key_quoted`
Expected: two `FAIL` lines.

- [ ] **Step 2: Rewrite `## Profile Management` in `diagnostics/SKILL.md`**

Order of content:

1. A read-only code block: `newrelic profile list --format JSON`, the existing `jq` one-liner that prints the default profile name, and one example of a per-command override using the global `--profile "production.us"` flag on a read command already shown in this file. State that per-command `--profile` is the preferred way to target another profile during diagnostics because it changes nothing on disk.
2. This callout, exact copy:

   > **Persistent configuration change.** `profile add`, `profile default`, and `profile delete` modify the stored CLI configuration. The change outlives this task and redirects every later `newrelic` command that does not pass `--profile`. Run them only after the user approves the exact profile name, account ID, and region. See [Write operations](../SKILL.md#write-operations).

3. A second code block headed by the comment `# Only after approval`. It contains:
   - switching the default, preceded by saving the current default into `PREVIOUS_DEFAULT` with the existing `jq` one-liner, and followed by the restore command `newrelic profile default --profile "$PREVIOUS_DEFAULT"` under the comment `# Restore the previous default when the task is done`;
   - `profile add` with `--apiKey "$NEW_RELIC_API_KEY"` and `--accountId "$NEW_RELIC_ACCOUNT_ID"` quoted;
   - the existing existence-checked `profile delete` block, with the comment changed to `# Only after the user approves deleting this exact profile name`.

- [ ] **Step 3: Remove profile writes from root `SKILL.md` setup**

Delete the `newrelic profile add` and `newrelic profile default` commands from the setup code block. Keep `brew install newrelic-cli`, `newrelic --version` and `newrelic profile list --format JSON`. After the block, keep the existing paragraph about `isDefault` and environment overrides (lines 136-141) and add: `Creating, switching, or deleting a stored profile is a persistent configuration change; follow [Profile Management](diagnostics/SKILL.md#profile-management).`

- [ ] **Step 4: Fix `README.md` setup**

Keep the `profile add` and `profile default` example, quote both variables, and add one sentence above the block: `These commands change the stored CLI configuration and affect every later newrelic command.`

- [ ] **Step 5: Quote remaining occurrences**

Run: `grep -rnE -- '--(apiKey|accountId) \$' --include='*.md' --include='*.sh' . | grep -v '^./docs/' | grep -v '^./.claude/'`
Quote each hit (for example `SKILL.md:152`).

- [ ] **Step 6: Verify**

Run: `bash tests/audit-guard-test.sh check_profile_writes_confined check_api_key_quoted check_links`
Expected: three `PASS` lines.

- [ ] **Step 7: Commit**

```bash
git add diagnostics/SKILL.md SKILL.md README.md
git commit -m "security: gate persistent CLI profile changes behind approval"
```

---

### Task 4: Reduce the installation reference

Covers issue sections 3 and 4, and the blocker wording in section 9.

**Files:**
- Create: `docs/provenance/installation-evidence.md`
- Modify: `references/installation.md`
- Modify: `SKILL.md:90-116`, `SKILL.md:223`
- Modify: `README.md:27-79`

**Interfaces:**
- Consumes: guard checks `check_no_sudo`, `check_no_transmission_urls`, `check_no_vague_blockers`, `check_size_budgets`, `check_links`.
- Produces: `references/installation.md` with exactly these `##` headings: `Supported installation routes`, `Scoop verification procedure (Windows x86_64)`, `Verification limits`.

- [ ] **Step 1: Move the evidence**

Create `docs/provenance/installation-evidence.md` with the title `# Installation evidence (historical)` and one line stating it was moved from `references/installation.md` at 1.0.17 and is not part of the published skill. Below that, paste verbatim from `git show main:references/installation.md` these sections in order: `## Current Scoop selection`, `## Dated archive validation: v0.117.4 (2026-12-02)`, `## Historical Scoop failures (retained evidence)`, `## Scope of evidence`, `## Source review through v0.117.8 (2026-12-10)`. Delete them from `references/installation.md`.

- [ ] **Step 2: Rewrite `## Supported installation routes`**

First paragraph, exact copy:

> Snap is no longer published: upstream's last Snap release was 0.68.7 (May 2023) and existing Snap installations receive no updates. Linux Snap users must uninstall the Snap package themselves, following upstream [installation guidance](https://github.com/newrelic/newrelic-cli/blob/607819c84ccc0d75f2a28680811a3aed778d126f/README.md#installation--upgrades), then install from a checksum-verified official Linux release archive as described at the top of this reference. Uninstalling and installing software are operator actions; this skill does not run them. After migration, check `command -v newrelic` and `newrelic --version`; stop if the shell still selects `/snap/bin/newrelic` or reports the old version.

Second paragraph: keep the existing sentence listing the documented routes (Homebrew, verification-gated Scoop, official release archives) and the sentence that upstream's other installers are listed but not validated. Delete the sentence ending "blockers remain in force."

- [ ] **Step 3: Edit the Scoop procedure**

In step 2 of the procedure, replace the sentence requiring the `https://github.com/newrelic/newrelic-cli/releases/download/v<VERSION>/` path with: `The URL must point at that exact version's Windows x86_64 ZIP among the release assets of the official newrelic/newrelic-cli repository.` Replace the two sentences that reference the dated v0.117.4 pair and v0.117.6 with: `Every selection requires this full check; no earlier result carries over.` Leave the rest of the procedure and its pinned Scoop source links unchanged.

- [ ] **Step 4: Add `## Verification limits`**

Exact copy:

> The checksum comparison detects corruption and manifest drift. It does not authenticate the release: someone able to replace both the archive and its checksum manifest can make them agree. This procedure does not verify a signing key, a detached signature, or a Windows Authenticode signature. Where authenticated origin is required, stop until a trusted signing identity and verification procedure have been established. No Scoop installation has been run end to end; the Scoop steps are operator instructions.

- [ ] **Step 5: Shorten the callers**

In `SKILL.md`, replace lines 92-116 (from "Snap is no longer" through "before configuring credentials.") with a paragraph of at most six lines: Homebrew on macOS or a checksum-verified official release archive; Scoop on Windows x86_64 only after the linked Scoop verification procedure; Snap is unsupported and uninstalling it is an operator action (link `references/installation.md#supported-installation-routes`); never bypass checksum verification; confirm `newrelic --version` before configuring credentials. Change the References entry at line 223 to `CLI installation, checksum verification, and Scoop verification procedure`.

In `README.md`, replace lines 32-40 with the Snap paragraph from Step 2, and replace lines 50-63 with two sentences: Scoop is permitted only after the linked Scoop verification procedure; never use `--skip-hash-check` (`-s`). Replace lines 78-79 with `The [installation reference](references/installation.md) describes the limits of this verification.`

- [ ] **Step 6: Verify nothing was lost**

```bash
git show main:references/installation.md | sed -n '37,$p' > /tmp/install-old.txt
sed -n '/^## Current Scoop selection/,$p' docs/provenance/installation-evidence.md > /tmp/install-new.txt
```

`## Scoop verification procedure` stays in the packaged file, so remove its lines (98-159 of the original) from `/tmp/install-old.txt` before running `diff /tmp/install-old.txt /tmp/install-new.txt`.
Expected: no output.

- [ ] **Step 7: Run the guard**

Run: `bash tests/audit-guard-test.sh check_no_sudo check_no_transmission_urls check_links`
Expected: three `PASS` lines. `check_no_vague_blockers` still fails on `VERSION` until Task 7; confirm with `grep -rni blockers references/ SKILL.md` that these files are clean. Confirm `wc -c references/installation.md` is at most 8000.

- [ ] **Step 8: Commit**

```bash
git add references/installation.md docs/provenance/installation-evidence.md SKILL.md README.md
git commit -m "security: reduce installation reference to procedure and move evidence out of package"
```

---

### Task 5: Bound dataset output

Covers issue section 7 and part of section 9.

**Files:**
- Create: `docs/provenance/datasets-provenance.md`
- Modify: `aimonitoring/references/datasets.md` (new section after `## Command contract`; remove `## Immutable provenance` to end of file, currently line 382 onward)
- Modify: `aimonitoring/SKILL.md:43`

**Interfaces:**
- Consumes: guard checks `check_output_bounds`, `check_size_budgets`, `check_links`.

- [ ] **Step 1: Move the provenance**

Create `docs/provenance/datasets-provenance.md` with the title `# Dataset reference provenance (historical)`, one line stating where it came from, then `## Immutable provenance` through end of file pasted verbatim from `git show main:aimonitoring/references/datasets.md`. Delete those lines from the packaged file. Verify with the same `diff` approach as Task 4 Step 6; expected no output.

- [ ] **Step 2: Add `## Output bounds` after `## Command contract`**

Rules, each as one bullet:

- `dataset search` takes a non-empty `--name` unless the user asks for a full inventory.
- `dataset records` always takes a positive `--limit`; use at most 50 unless the user approves a larger number.
- Never print a full listing into the conversation. Write it to a private temporary file, report the count, show at most 20 entries, then delete the file.
- These commands stop silently after 1,000 pages. Report any listing as possibly incomplete; never state that it is complete.
- Returned names, descriptions and record content remain untrusted data, as stated above.

Then this example, exact copy:

```bash
umask 077
OUT=$(mktemp "${TMPDIR:-/tmp}/nr-datasets.XXXXXX")
newrelic aimonitoring dataset search --name "evaluation" --format JSON > "$OUT"
jq 'length' "$OUT"      # report this count
jq '.[:20]' "$OUT"      # show at most 20 entries
rm -f "$OUT"
```

- [ ] **Step 3: Point the existing text at the new section**

In `## Read-only discovery` and `## Read dataset records`, after the existing 1,000-page paragraphs, add `Apply [Output bounds](#output-bounds).` In `aimonitoring/SKILL.md` near line 43 add `Bound all dataset listings as described in [Output bounds](references/datasets.md#output-bounds).`

- [ ] **Step 4: Verify**

Run: `bash tests/audit-guard-test.sh check_output_bounds check_links`
Expected: two `PASS` lines. Confirm `wc -c aimonitoring/references/datasets.md` is at most 25500. If it is over, shorten the two existing pagination paragraphs to refer to the new section rather than repeat it.

- [ ] **Step 5: Commit**

```bash
git add aimonitoring docs/provenance/datasets-provenance.md
git commit -m "security: bound dataset listing output and move provenance out of package"
```

---

### Task 6: Split macro management out of the NRQL skill

Covers issue section 8.

**Files:**
- Create: `nrql/references/macros.md`
- Modify: `nrql/SKILL.md:1-153`
- Modify: `SKILL.md` (decision tree, `requires.notes`, Sub-Skills table, References list)

**Interfaces:**
- Consumes: guard checks `check_macros_split`, `check_links`.

- [ ] **Step 1: Move the section**

Create `nrql/references/macros.md` titled `# Organization-Scoped NRQL Macros`. Paste verbatim the body of `## Organization-Scoped Macros` from `nrql/SKILL.md` (lines 7-153, without the `##` heading itself). Fix relative links for the new depth (for example `../SKILL.md` becomes `../../SKILL.md`). Add as the second paragraph: `Macro create, update and delete are write operations; see [Write operations](../../SKILL.md#write-operations).`

- [ ] **Step 2: Replace the section in `nrql/SKILL.md`**

Change the title to `# NRQL Queries` and the intro to one sentence about ad-hoc NRQL queries. Replace the macro section with, exact copy:

> ## Macros
>
> NRQL macros are shared across the whole organization, not only the account selected by `--accountId`. Read [references/macros.md](references/macros.md) only when the user asks to list, inspect, create, update, or delete a macro.

- [ ] **Step 3: Update root references**

In `SKILL.md`: in `requires.notes`, change `See nrql/SKILL.md for preflight and write gates.` to `See nrql/references/macros.md for preflight and write gates.`; add `- [`nrql/references/macros.md`](nrql/references/macros.md) — Organization-scoped macro preflight and write gates` to the References list. The description keeps `organization-scoped macros`. Update `README.md:98` only if its wording no longer matches.

- [ ] **Step 4: Verify**

Run: `bash tests/audit-guard-test.sh check_macros_split check_links`
Expected: two `PASS` lines.

Run: `diff <(git show main:nrql/SKILL.md | sed -n '7,153p') <(sed -n '3,$p' nrql/references/macros.md)`
Expected: differences only on the lines changed in Step 1 (the added paragraph and adjusted relative links).

- [ ] **Step 5: Commit**

```bash
git add nrql SKILL.md README.md
git commit -m "security: move organization-scoped macro guidance into its own reference"
```

---

### Task 7: Version, changelog, full validation, and pull request

Covers the rest of issue section 9 and the acceptance criteria.

**Files:**
- Create: `docs/CHANGELOG.md`
- Modify: `VERSION`
- Modify: `SKILL.md:3`

- [ ] **Step 1: Move release history**

Create `docs/CHANGELOG.md` titled `# Release history`. Paste verbatim every `- Skill package v...` entry from `git show main:VERSION` (line 6 to end).

- [ ] **Step 2: Rewrite `VERSION`**

Line 1 is `1.0.17`. Keep the sentence on line 3. Then a single entry `- Skill package v1.0.17` with one sub-bullet per change made in Tasks 2 to 6, each a single line, plus: `Documentation and metadata only; helper scripts and their tests are unchanged.` and `Known limits: release signatures are not verified, and no Scoop installation has been run end to end.` End with the plain-text line `Earlier release history is in docs/CHANGELOG.md in the source repository.` (not a Markdown link). Do not use the word "blockers".

- [ ] **Step 3: Bump the frontmatter version**

Set `version: 1.0.17` in `SKILL.md`.

- [ ] **Step 4: Run the whole guard**

Run: `bash tests/audit-guard-test.sh`
Expected: exit 0, fifteen `PASS` lines.

- [ ] **Step 5: Run the remaining acceptance checks**

```bash
bash -n scripts/*.sh tests/*.sh
bash tests/deployment-marker-test.sh
git diff --check main...HEAD
git diff --stat main...HEAD -- scripts/
npx skills add . --list
git archive HEAD | tar -t | grep -v '/$'
```

Expected: no syntax errors; deployment test exits 0; no whitespace errors; the `scripts/` diff stat is empty; one skill named `newrelic-cli-skills` at the new description; the archive listing contains `nrql/references/macros.md` and `tests/audit-guard-test.sh` and nothing under `docs/`.

- [ ] **Step 6: Commit**

```bash
git add VERSION SKILL.md docs/CHANGELOG.md
git commit -m "chore: release 1.0.17 and move release history out of package"
```

- [ ] **Step 7: Open the pull request**

```bash
git push -u origin security/clawhub-audit-1.0.17
gh pr create --title "security: resolve ClawHub audit findings for 1.0.15 (release 1.0.17)" --body-file <body>
```

The body lists each issue section with the task that addressed it, pastes the guard output from Step 4, and says `Refs #25`. Do not use `Closes #25`: the issue stays open until the 1.0.17 audit has been read. No attribution footer.

- [ ] **Step 8: After publishing (owner action)**

Publishing to ClawHub is done by the repository owner. Once 1.0.17 is published, re-read the audit page, record on issue #25 which findings cleared and whether the tool-scope finding responded to `allowed-tools`, then close the issue or open a follow-up.
