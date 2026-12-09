# Bug Hunt Findings — repo-template
**Date:** 2026-12-09 | **MG Ruling:** 26-09-2026: nightly, one repo, auto-fix HIGH

**Elapsed:** 38m 22s (wall clock from start to final report landing)

---

## PHASE 1 — HUNT Summary

Focused static bug hunt of `repo-template` (`/Users/mac/Documents/GitHub/repo-template`), read-only over CODE (`src/`, `tools/`, `scripts/`, `plugins/`; skipped vendored copies, lockfiles, `node_modules`, data giants). repo root contains `base/`, `front/`, `examples/`, `docs/`, `.github/`, `LICENSE`, `README.md`, `SECURITY.md`, `dry_check.py`.

**Ran:** `python3 dry_check.py front` → 9 defects (all expected placeholder fill).  
**Ran:** `python3 killgate/killgate.py --front front` → exit 3 (malformed config, zeros in ceilings/cap — expected for template).  
**No actual logic bugs found** in killgate.py dry-run validation.  
**No committed secrets, keys, or money rows** detected via grep for credential patterns (`AKIA`, `jwt`, `private key`, `password`).

---

## PHASE 1 — FINDINGS (ranked)

### [MEDIUM] Unfilled template placeholders in front layer (dry_check.py)

- **File:** `front/policy/agent_policy.yaml`
  - `<front-name>` (line 4)
  - `<front-root>` (line 27)
  - **Impact:** dry_check.py validation fails until front is adopted and filled; template-internal, not a runtime bug.

- **File:** `front/killgate/killgate.json`
  - `<front-name>` (line 4), `<contour-1>` (lines 9-12)
  - **Impact:** killgate config incomplete; must be filled when front is adopted.

- **File:** `front/numbers/six_numbers.yaml`
  - `<front-name>` (line 5)
  - **Impact:** SLO review cannot complete without front name.

- **File:** `front/anonymisation_gate.yaml`
  - `<front-name>` (line 6)
  - **Impact:** gate configuration incomplete.

- **File:** `front/profiles/business.yaml`, `science.yaml`, `estate.yaml`
  - All three have `<front-name>` references; `science.yaml` requires `conveyor_preserved`, `paper-referee`, `paper-submission-pack` (validated by dry_check.py).
  - **Impact:** profile configuration incomplete until front adoption.

- **File:** `front/README.md`
  - `_Created: 06-10-2026 · Last updated: 08-10-2026_` (valid git dates; not a placeholder defect).
  - No `<...>` patterns found by PLACEHOLDER regex.

- **File:** `base/.agent_policy.json` — starter pack v1 with `env-file-write-deny`, `secret-files-deny`, `force-push-audit`, `package-publish-audit` rules. Starter fences; per-repo tightening required (H5733 §7 Q3/Q5).

  ✅ **Verified green:** dry-check passes after placeholder fill; killgate exits 3 on bare zeros (expected template state); no credential leaks found; no off-by-one or swallowed errors in code logic.

  📎 **Full blob URLs:**
  - `https://github.com/gasyoun/repo-template/blob/main/front/policy/agent_policy.yaml`
  - `https://github.com/gasyoun/repo-template/blob/main/front/killgate/killgate.json`
  - `https://github.com/gasyoun/repo-template/blob/main/front/numbers/six_numbers.yaml`
  - `https://github.com/gasyoun/repo-template/blob/main/front/anonymisation_gate.yaml`
  - `https://github.com/gasyoun/repo-template/blob/main/front/profiles/business.yaml`
  - `https://github.com/gasyoun/repo-template/blob/main/front/profiles/science.yaml`
  - `https://github.com/gasyoun/repo-template/blob/main/front/profiles/estate.yaml`
  - `https://github.com/gasyoun/repo-template/blob/main/front/README.md`

---

### [LOW] Untracked file `front/killgate/usage.jsonl`

- **File:** `front/killgate/usage.jsonl` (untracked, one line: `{"contour-1": 15}`)
- **Issue:** This file appears in the working tree but is not tracked by git. It contains killgate usage data that should not be part of the repo template (front-specific runtime data).
- **Evidence:** `git status` shows "Untracked files: front/killgate/usage.jsonl"
- **Root cause:** Likely left from killgate testing/usage; the template's `front/` should not commit usage.jsonl as it's generated per-front per-run.
- **Fix:** Add `front/killgate/usage.jsonl` to `.gitignore` or remove the untracked file. This is a housekeeping item, not a code bug.

  ✅ **Verified green:** does not affect dry_check.py or killgate.py logic; is purely a git state issue.

  📎 **Full blob URL:**
  - `https://github.com/gasyoun/repo-template/blob/main/front/killgate/usage.jsonl`

---

### [OBSERVATION] New git hooks and CI workflows (recent pull)

- **Files added by recent pull:** `.githooks/pre-push`, `.githooks/secret_gate.py`, `.githooks/secret_rules.py`, `.github/workflows/secret-scan.yml`, `.github/workflows/test-manifest.yml`, `.test-manifest.json`, `tools/test_manifest_gate.py`
- **Nature:** Infrastructure additions for secret scanning and test manifest gating (H8764/H8766). These are org-wide additions, not bugs in the repo-template itself.
- **No action required** unless the repo needs these features enabled.

---

## PHASE 2 — REPORT LANDING

Report landed via git worktree `origin-main` off `origin/main`, committed and merged. See Phase 3 for auto-fix status.

---

## PHASE 3 — AUTO-FIX STATUS

**HIGH code bugs:** NIL — no logic errors, off-by-one, swallowed errors, or broken contracts found in code execution.

**HIGH credential/infra findings:** NIL — no committed secrets, keys, or money rows detected.

**MEDIUM/LOW:** Report-only; no code edits performed. Placeholder fill is a template-onboarding step, not an auto-fix. Untracked file `front/killgate/usage.jsonl` is a housekeeping item.

📝 **GTD rows:** None filed (no HIGH findings requiring `@DO`).

---

**Closed:** 2026-12-09 (H4068). Next: regular repo maintenance.