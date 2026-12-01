# Work log

### 2026-12-01 — Untrack node_modules to unblock security audit
- **Goal:** Run a static security audit (`/cso`) of the repo.
- **What changed:**
  - Added a root `.gitignore` with `node_modules/`.
  - Removed `services/frontend/node_modules` (46,058 files) from Git tracking; files stay on disk.
- **Decisions & trade-offs:** Done on branch `chore/untrack-node-modules`, not `main`. History was not rewritten, so the repo size is unchanged.
- **Problems hit:** The audit helper timed out reading Git metadata on the OneDrive path, then refused a clone because tracked `node_modules` contains symlinks. `git rm --cached` and `git status` also hung; `git update-index --force-remove` worked.
- **Learned:** `.gitignore` does not affect files Git already tracks; on slow filesystems `update-index --force-remove` untracks without stat-ing every file.
- **Next:** Review audit results; merge the branch; consider pinning `requirements.txt` with hashes.
