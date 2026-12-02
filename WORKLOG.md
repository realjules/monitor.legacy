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

### 2026-12-01 — Fix security audit items
- **Goal:** Fix the issues raised by the `/cso` static audit.
- **What changed:**
  - Grafana anonymous role is now Viewer and its port is loopback-only in the dev and fast compose files.
  - `requirements.txt` pinned to versions that resolve on Python 3.9.
  - Workflow templates: removed the pull-request trigger from `deploy.yml`; pinned two `@master` actions to commit SHAs.
  - `readmes.md` sample reads the database URL from `DATABASE_URL`.
- **Decisions & trade-offs:** Backend authentication was not added; the services are stubs and it needs a design decision. Pins have no hashes.
- **Problems hit:** The resolver picks bcrypt 5, which passlib 1.7.4 cannot use; pinned bcrypt 4.0.1.
- **Learned:** `pip install --dry-run --python-version 3.9 --report` resolves pins for another Python without installing.
- **Next:** Design real auth before handlers touch data; build the images to confirm the pins; rerun `/cso`.

### 2026-12-02 — Separate legacy from the current app
- **Goal:** Keep the legacy project in its own repository, apart from the current app.
- **What changed:**
  - This branch is the legacy project only: local legacy `main` plus what `monitor.legacy` on GitHub already had.
  - `services/frontend/package-lock.json` updated to patched versions (23 known issues down to 2).
  - Dropped three committed `.pyc` files and ignored `__pycache__`.
- **Decisions & trade-offs:** The earlier unification into the current app's repository was undone; it mixed two incompatible stacks.
- **Problems hit:** This folder's remote pointed at the current app's repository, not the legacy one.
- **Learned:** Check `git remote -v` against the folder's purpose before merging across histories.
- **Next:** Push to `monitor.legacy`; React Router 7 upgrade for the last two advisories.

### 2026-12-02 — Single-author history
- **Goal:** Show one contributor on GitHub.
- **What changed:**
  - Rewrote `main` so every commit has the owner as author and committer.
  - Removed co-author lines from commit messages.
- **Decisions & trade-offs:** Full rewrite chosen over leaving history alone; all commit hashes changed and a force push was needed. File contents are identical.
- **Problems hit:** None.
- **Learned:** GitHub lists contributors from commit authors and `Co-Authored-By` lines on the default branch.
- **Next:** Re-clone any other copies of this repository; old hashes no longer exist.

### 2026-12-02 — Drop unused Python dependencies
- **Goal:** Clear the Dependabot alerts raised on `requirements.txt`.
- **What changed:**
  - Removed `aiohttp`, `python-multipart`, `python-jose`, `passlib`, `bcrypt`, `requests` and `python-dotenv`; no code in this repository imports them.
- **Decisions & trade-offs:** Removing beats upgrading: fixed releases need a newer Python than the 3.9 images, and `python-jose` has no fixed release.
- **Problems hit:** The alerts only appeared after the versions were pinned, because unpinned entries cannot be matched to advisories.
- **Learned:** Check a pin against an advisory database at the time of pinning.
- **Next:** React Router 7 upgrade; move the images off Python 3.9, which is end of life.

### 2026-12-02 — React Router 7; zero known advisories
- **Goal:** Close the last Dependabot alerts on the legacy project.
- **What changed:**
  - `react-router-dom` 6 to 7.18.7 in `services/frontend`, with a regenerated lockfile; `npm audit` reports 0.
  - Frontend Dockerfile moved to Node 20, which React Router 7 requires.
  - Added `.github/dependabot.yml`: one grouped update PR per month for npm and pip.
- **Decisions & trade-offs:** No source changes were needed; the app only uses router APIs that are unchanged in v7.
- **Problems hit:** `tsc` reports 45 type errors, identical before and after the upgrade (MUI styled props, missing Node types); the Vite build passes.
- **Learned:** React Router 7 still ships `react-router-dom`, so v6 imports keep working.
- **Next:** Fix the existing type errors; move the Python images off 3.9.
