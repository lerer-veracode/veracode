# Veracode upstream sync

Keeps your org's `veracode` repo up to date with Veracode's
[`veracode/github-actions-integration`](https://github.com/veracode/github-actions-integration),
so you get Veracode's new features and fixes without losing your own settings.

**How it works**
- Runs every **Monday at 04:00 Sydney time**, and on demand (**Actions** → **Sync from upstream** → **Run workflow**).
- Merges Veracode's latest changes into your `main` branch.
- If a change can't be merged automatically, it leaves `main` untouched and opens a pull request for you to resolve.

**What the sync never changes** (listed in `PROTECTED_PATHS` in the workflow):
- `veracode.yml`: your scan settings. Veracode's changes to it are listed in each run's summary, not applied.
- `repo_list.yml`: your list of repos to scan.
- `helper/cli/`: the Veracode CLI binaries. Your repo's own daily **Update the Veracode CLI** job keeps these current.
  Don't disable that job.

**Requirement:** your `veracode` repo must have been **imported or forked** from Veracode's repo,
as Veracode's setup instructions describe. A repo built by copying files has no shared history,
and the sync stops with an error saying so.

---

## Step 1: Create a credential

The sync has to push Veracode's changes to files in `.github/workflows/`. GitHub doesn't let the
workflow's built-in token do that, so it needs its own credential. Set up **one** of these:

- **Option A: Fine-grained PAT**, saved as the `SYNC_TOKEN` secret. Quickest to set up; owned by a person.
- **Option B: Org-owned GitHub App**, with the `APP_CLIENT_ID` variable and the `APP_PRIVATE_KEY` secret. Owned by the org, not a person.

If both are set, the workflow uses the app.

### Option A: Fine-grained PAT (no expiry)

1. Profile picture → **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
2. Fill in:
   - **Expiration:** **No expiration**. Your org can block this with a maximum-lifetime policy.
   - **Resource owner:** your **org**
   - **Repository access:** **Only select repositories** → `veracode`
   - **Repository permissions:** **Contents**, **Workflows** and **Pull requests**, each set to **Read and write**. Leave everything else at **No access**.
   - **Metadata: Read-only** is switched on automatically and marked required. Leave it.
3. Click **Generate token** and copy it. It's shown only once.
4. In the `veracode` repo: **Settings** → **Secrets and variables** → **Actions** → **New repository secret**. Name it `SYNC_TOKEN` and paste the token.

If the org requires approval, the token does nothing until an admin approves it.

### Option B: Org-owned GitHub App

There's no such thing as an "org PAT". An org-owned **GitHub App** is the
equivalent: it belongs to the org, it isn't tied to anyone's account, and
nothing breaks if a person leaves.

- The workflow creates a short-lived token (valid 1 hour) from the app on every run.
- So there's no token to renew. You only store the app's private key.

#### B1. Register the app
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

#### B2. Get the Client ID and a private key
1. On the app's settings page, copy the **Client ID**. It is *not* the App ID.
2. Scroll to **Private keys** → **Generate a private key**. A `.pem` file downloads.

#### B3. Install the app on the repo
1. In the app's settings sidebar, click **Install App** → **Install** next to your org.
2. Choose **Only select repositories**, then select **`veracode`**.
3. Confirm the install.

#### B4. Store the Client ID and key in the `veracode` repo
Go to the repo → **Settings** → **Secrets and variables** → **Actions**:
- **Variables** tab → **New repository variable**
  - Name: `APP_CLIENT_ID`, Value: the Client ID
- **Secrets** tab → **New repository secret**
  - Name: `APP_PRIVATE_KEY`, Value: the **entire** `.pem` contents, including the `-----BEGIN…` and `-----END…` lines

Then delete the downloaded `.pem` from your laptop.

---

## Step 2: Install the workflow and run it

1. In your `veracode` repo on GitHub: **Add file** → **Create new file**.
2. Name it `.github/workflows/sync-upstream.yml`, paste in the workflow, and click **Commit changes**.
3. Run it once: **Actions** → **Sync from upstream** → **Run workflow**.
   The first run usually ends with **Merged and pushed**. After that, runs say **Already up to date** until Veracode changes something.

**To change the schedule**, edit the `cron` and `timezone` lines at the top of the workflow.
`timezone` takes any IANA name, such as `Australia/Melbourne` or `America/New_York`.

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

## If a run reports merge conflicts

1. Open the pull request from the `upstream-sync` branch.
2. Resolve the conflicts. For `veracode.yml`, `repo_list.yml` or `helper/cli/`, keep **your** side.
3. Merge the pull request.

Until you merge it, later runs leave that branch alone, so your fixes aren't overwritten.
