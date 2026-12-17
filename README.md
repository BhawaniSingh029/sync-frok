<p align="center">
  <img src="https://img.shields.io/badge/sync-daily-6f42c1?style=for-the-badge" alt="Syncs every day">
  <img src="https://img.shields.io/badge/setup-5%20minutes-2ea44f?style=for-the-badge" alt="Five minute setup">
  <img src="https://img.shields.io/github/stars/BhawaniSingh029/sync-frok?style=for-the-badge&logo=github&color=f5c518" alt="GitHub stars">
  <img src="https://img.shields.io/github/forks/BhawaniSingh029/sync-frok?style=for-the-badge&logo=github" alt="GitHub forks">
</p>

<h1 align="center">Fork Sync</h1>

<p align="center">
  <b>Fork a repo once. Wake up with it already up to date.</b><br>
  One private repo on your account keeps every fork you own level with upstream.<br>
  Your forks stay clean: no workflow file, no extra commit, nothing that counts as your contribution.
</p>

<p align="center">
  <a href="https://github.com/BhawaniSingh029/sync-frok/generate"><b>Use this template</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/BhawaniSingh029/sync-frok"><b>Star this repo</b></a>
  &nbsp;·&nbsp;
  <a href="#-make-it-yours">Set it up</a>
</p>

---

## Why people star it

Clicking **Sync fork** on ten repositories gets old. This workflow does that click for you, every day, for every fork in your account.

| | You, before | You, after |
|---|---|---|
| New commits on upstream | Open each fork and click Sync | Already on your fork by morning |
| A fork you created yesterday | Easy to forget | Picked up on the next run |
| A fork with your own commits | Risk of wiping them | Left alone, and flagged for you |
| Proof it worked | None | A monthly email, plus the Actions summary |

```mermaid
flowchart TD
  A[Every day at 11:13 IST] --> B[List every fork you own]
  B --> C{Does this fork have commits of your own?}
  C -->|No| D[Fast-forward it to upstream]
  C -->|Yes| E[Leave it untouched and flag it]
  D --> F[Summary in Actions and a monthly email]
  E --> F
```

## What you get

- **Daily sync** at 11:13 AM IST (05:43 UTC), plus a run whenever you update the workflow file.
- **New forks join by themselves.** Fork something today, and tomorrow's run includes it. No list to maintain.
- **Your work is safe.** A fork that is ahead of upstream is never reset unless you ask, and only for the repos you name.
- **It only writes to your forks.** Upstream repositories are read, never pushed to.
- **A monthly report** arrives as a GitHub issue, which emails you if you watch the repo.
- **One token alert.** Missing, expired, expiring within 14 days, or missing the `workflow` scope: one issue, and it closes itself once the token is fixed.
- **No failure mail.** A problem is reported inside the run. GitHub does not send a red-X email.
- **It stays awake.** Each run re-enables the workflow, so GitHub's 60-day inactivity rule cannot switch it off.

## Make it yours

You want a **new repo on your account**, kept **private**. A normal fork of this repository stays idle: the workflow skips forks of itself, so the green Fork button will not sync anything.

**1. Copy it onto your account**

Click **[Use this template](https://github.com/BhawaniSingh029/sync-frok/generate)**, name the repo (for example `fork-sync`), and set it to **Private**.

Or create an empty private repo yourself and push this project into it:

```bash
git clone https://github.com/BhawaniSingh029/sync-frok.git fork-sync
cd fork-sync
rm -rf .git
git init
git add .
git commit -m "Start my fork sync"
git branch -M main
git remote add origin https://github.com/<your-username>/fork-sync.git
git push -u origin main
```

**2. Add a token**

Create a [classic personal access token](https://github.com/settings/tokens/new) with the **`repo`** and **`workflow`** scopes. On your new repo open **Settings → Secrets and variables → Actions → New repository secret**:

| Name | Value |
|---|---|
| `SYNC_TOKEN` | the `ghp_...` token |

**3. Watch the first run**

Pushing the workflow starts it. Open the **Actions** tab, click **Sync Forks**, and read the **Summary**. From the next morning it runs on its own.

Keep **Issues** enabled and stay **Watching** the repo (the default when you create it) so the monthly report and token alerts reach your inbox.

If an older fork still contains its own `sync.yml`, delete that file from the fork. One central workflow is the whole point.

## Run it by hand

**Actions → Sync Forks → Run workflow.**

| Option | What it does |
|---|---|
| `repos` | Only these forks, comma-separated (`public-apis,owner/repo`). Empty means all of them. |
| `force` | Make the forks named in `repos` match upstream exactly. This **discards their own commits**. Ignored when `repos` is empty, so a blank run can never wipe your work. |
| `dry_run` | Print what would happen and change nothing. |
| `send_report` | Open the report issue now, which emails you. |

## Skip a fork

**Settings → Secrets and variables → Actions → Variables → New variable**

| Name | Example |
|---|---|
| `SYNC_EXCLUDE` | `my-experiment,owner/other-fork` |

## Read the summary

| | Meaning |
|---|---|
| ✅ | In sync with upstream |
| 🔶 | Your fork has its own commits, so it was left as it is. Reset it later with `repos` + `force` if you mean to. |
| ⚠️ | Could not sync: upstream is missing or private, the token is short a scope, or the branch is protected. |
| ⏭️ | Skipped: on your exclude list, archived, or not a fork. |

## Worth knowing

- The **default branch** is what gets synced. Other branches and tags stay as they are.
- Forks on your **personal account** are found automatically. A fork that lives in an organisation is synced when you pass its full name in `repos`, for example `my-team/some-lib`.
- If upstream **rewrites history**, your fork shows 🔶 until you reset that one repo with `force`.
- A brand-new fork is already current. The next morning's run is what keeps it that way. GitHub has no "you just forked this" event to hook.
- A single huge repository gets **10 minutes** per git fetch or push. If that is not enough, that fork is marked ⚠️ and the rest of the list continues.

## Security

Keep **your** copy private. The token is stored as an Actions secret, and this workflow has no pull-request trigger, so outside code never sees it. The token can still read and write your repositories, which is why the repo that holds `SYNC_TOKEN` should be private and limited to you.

The public project you are reading now is the one to star and copy. Your running copy is the private one.

## Like it?

<p align="center">
  <a href="https://github.com/BhawaniSingh029/sync-frok"><b>★ Star Fork Sync</b></a>
  &nbsp;&nbsp;so the next person can skip the Sync fork button too.
</p>
