# Upstream sync: maintainer guide

Maintainer copy: setup, test plan and test history. The handout for users is
`upstream-sync-setup.md` (it leaves out the test repo and the test steps).

Applies to `.github/workflows/sync-upstream.yml`.

**What the sync never changes** (set in `PROTECTED_PATHS` in the workflow):
- `veracode.yml`: your scan settings. Upstream's changes to it are listed in each run's summary, not applied.
- `repo_list.yml`: your list of repos to scan.
- `helper/cli/`: the Veracode CLI binaries. Your repo's own daily "Update the Veracode CLI" job keeps these current. Taking upstream's copies would cause a binary-file conflict on every sync.

Steps, in order:

1. **Create an empty `veracode-test`** (Step 1). The credential in Step 2 must include this repo, so it has to exist first.
2. **Create a credential** (Step 2). Set up **one** of these:

   - **Option A: Fine-grained PAT**, saved as the `SYNC_TOKEN` secret. Quickest to set up; owned by a person.
   - **Option B: Org-owned GitHub App**, with the `APP_CLIENT_ID` variable and the `APP_PRIVATE_KEY` secret. Owned by the org, not a person.

3. **Copy `veracode` into `veracode-test`** (Step 3).
4. **Prepare and run the tests** (Step 4).

If both credentials are set, the workflow uses the app. If neither is set, it falls back to
the built-in token, which fails whenever Veracode changes a workflow file.

---

## Step 1: Create an empty `veracode-test` repo

On GitHub, create a **private, empty** repo `<org>/veracode-test`. Don't add a README, .gitignore or licence.

It must exist before Step 2, because the credential has to include it.

---

## Step 2, Option A: Fine-grained PAT (no expiry)

1. Profile picture → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
2. Fill in:
   - **Expiration:** **No expiration**. Your org can block this with a maximum-lifetime policy.
   - **Resource owner:** your **org**
   - **Repository access:** **Only select repositories** → `veracode`, `veracode-test`
   - **Repository permissions:** **Contents**, **Workflows** and **Pull requests**, each set to **Read and write**. Leave everything else at **No access**.
   - **Metadata: Read-only** is switched on automatically and marked required. Leave it.
3. Click **Generate token** and copy it. It's shown only once.
4. In each repo: **Settings** → **Secrets and variables** → **Actions** → **New repository secret**. Name it `SYNC_TOKEN` and paste the token.

If the org requires approval, the token does nothing until an admin approves it.

---

## Step 2, Option B: Org-owned GitHub App

There's no such thing as an "org PAT". An org-owned **GitHub App** is the
equivalent: it belongs to the org, it isn't tied to anyone's account, and
nothing breaks if a person leaves.

- The workflow creates a short-lived token (valid 1 hour) from the app on every run.
- So there's no token to renew. You only store the app's private key.

### B1. Register the app
1. Click your profile picture (top-right) → **Your organizations** → **Settings** next to your org.
2. In the left sidebar: **Developer settings** → **GitHub Apps** → **New GitHub App**.
3. Fill in:

   | Field | Value |
   |---|---|
   | **GitHub App name** | `<org>-veracode-sync`. Max 34 characters, and it must be unique across GitHub. |
   | **Homepage URL** | `https://github.com/<org>/veracode` |
   | **Webhook → Active** | **Untick** (the app needs no webhooks) |

4. **Repository permissions.** Set these three and leave everything else at **No access**:

   | Permission | Access |
   |---|---|
   | **Contents** | Read and write |
   | **Workflows** | Read and write |
   | **Pull requests** | Read and write |

   If **Metadata** shows as read-only and required, leave it.
5. **Organization permissions / Account permissions:** set nothing.
6. **Where can this GitHub App be installed?** → **Only on this account**.
7. Click **Create GitHub App**.

### B2. Get the Client ID and a private key
1. On the app's settings page, copy the **Client ID**. It is *not* the App ID.
2. Scroll to **Private keys** → **Generate a private key**. A `.pem` file downloads.

### B3. Install the app on the repos
1. In the app's settings sidebar, click **Install App** → **Install** next to your org.
2. Choose **Only select repositories**, then select **`veracode`** and **`veracode-test`**.
3. Confirm the install.

### B4. Store the Client ID and key (in each repo the workflow runs in)
Go to the repo → **Settings** → **Secrets and variables** → **Actions**:
- **Variables** tab → **New repository variable**
  - Name: `APP_CLIENT_ID`, Value: the Client ID
- **Secrets** tab → **New repository secret**
  - Name: `APP_PRIVATE_KEY`, Value: the **entire** `.pem` contents, including the `-----BEGIN…` and `-----END…` lines

Do this in both `veracode` and `veracode-test`. Or create them once as **org**
secrets/variables restricted to those two repos.

Then delete the downloaded `.pem` from your laptop.

---

## Step 3: Copy `veracode` into `veracode-test` (with history)

The sync needs `veracode-test` to share git history with Veracode's repo, so copy
the history with git. Uploading the files through the website won't work.
This needs **git** installed on your computer. Check by running `git --version`
in a terminal (macOS: Terminal; Windows: PowerShell or Git Bash).

1. In the terminal, go to a folder with a few GB free (the copy is about 1.4 GB), then run:
   ```bash
   git clone --bare https://github.com/<org>/veracode.git
   cd veracode.git
   git push --mirror https://github.com/<org>/veracode-test.git
   ```
2. If git asks you to sign in:
   - **Username:** your GitHub username
   - **Password:** paste the **PAT from Step 2, Option A**. It has the Workflows permission this push needs. Your normal GitHub password won't work. (If you chose Option B, create a short-lived fine-grained PAT with the same settings just for this push.)
3. When the push finishes, the temporary copy can go:
   ```bash
   cd ..
   ```
   Then delete the `veracode.git` folder (in Finder or Explorer, or `rm -rf veracode.git` on macOS/Linux).
4. Add the sync workflow to `veracode-test` on GitHub:
   **Add file** → **Create new file** → name it `.github/workflows/sync-upstream.yml`
   → paste the workflow → **Commit changes**.

---

## What a run looks like

**Run summary** (open the run in the **Actions** tab; it's below the job):
- One section per protected path:
  - *"Upstream changed this file since the last sync (not applied)"*: Veracode changed it since your last sync, with their exact changes. Copy anything you want into your file by hand.
  - *"Full difference: yours (-) vs upstream (+)"*: everything that differs between your copy and Veracode's. For `veracode.yml` this is normally your own settings.
  - For `helper/cli`, the files are listed rather than diffed: **A** = only Veracode has it, **D** = only you have it.
- The last line is the result: **Already up to date**, **Merged and pushed**, or **Merge conflicts** (with a PR to resolve).

**Expected in the log (not errors):**
- `remote: warning: File helper/cli/veracode-cli_… is … MB; this is larger than GitHub's recommended maximum file size of 50.00 MB`: Veracode's CLI binaries. GitHub only rejects files over 100 MiB.
- `CONFLICT (rename/rename): helper/cli/veracode-cli_…`: your CLI version differs from Veracode's. The workflow then puts your `helper/cli/` back, and the run still ends with "Merged and pushed".
- `Notice: Upstream changed <file> since the last sync`: points you to the run summary.

---

## Step 4: Prepare and run the tests

### 4a. Make the test repo "behind" upstream so there's something to sync
A copy of an up-to-date repo just reports "Already up to date". To test properly,
move it back 20 upstream commits and keep your customisations:
```bash
git clone https://github.com/<org>/veracode-test.git && cd veracode-test
git remote add upstream https://github.com/veracode/github-actions-integration.git
git fetch upstream
git reset --hard upstream/main~20
git checkout origin/main -- veracode.yml repo_list.yml helper/cli .github/workflows/sync-upstream.yml
git commit -m "test: restore our customised files"
git push --force origin HEAD:main
```

### 4b. Stop Veracode's daily job in the test repo
Upstream includes **Update the Veracode CLI** (`update-cli.yml`), which runs daily and commits.
In `veracode-test`: **Actions** → **Update the Veracode CLI** → **⋯** → **Disable workflow**.

### 4c. Run the tests (Actions → Sync from upstream → Run workflow)

| # | Do this first | Expect |
|---|---|---|
| 1 | Nothing (after 4a) | **Merged and pushed**. `veracode.yml`, `repo_list.yml` and `helper/cli/` are unchanged. The summary lists upstream's changes to them. |
| 2 | Run again | **Already up to date** |
| 3 | Repeat 4a, then edit a line in a `.github/workflows/*.yml` file that upstream also changed, and push | A PR from `upstream-sync`. `main` is untouched. |
| 4 | Run again without touching the PR | The branch is left as is, and no second PR is opened. |
| 5 | Resolve the PR's conflicts on GitHub (don't merge), then run again | Your resolution is still the branch tip. |
| 6 | Merge the PR | `veracode.yml`, `repo_list.yml` and `helper/cli/` on `main` are still yours. |

Once all six pass, copy the workflow to the real `veracode` repo (its credential is already in place from Step 2).

### Test history
| Date | Where | Result |
|---|---|---|
| 17 Dec 2026 | `lerer-veracode/veracode-test` (GitHub) | Tests 1–2 passed. The first run merged 189 upstream commits (25 files); `veracode.yml`, `repo_list.yml` and `helper/cli/` were unchanged. The second run said "Already up to date". |
| 17 Dec 2026 | Local simulation against Veracode's real history | Tests 1–6 passed, including the conflict PR, keeping a manual fix, and merging the PR. |
