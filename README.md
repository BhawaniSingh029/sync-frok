<h1 align="center">Fork Sync</h1>

<p align="center">
  <a href="https://github.com/BhawaniSingh029/sync-frok">
    <img src="https://img.shields.io/badge/%E2%98%85-Star_this_repo-f5c518?style=for-the-badge&labelColor=24292f" alt="Star this repo">
  </a>
</p>

<p align="center">
  so the next person can skip the <b>Sync fork</b> button too.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/sync-every_morning-6f42c1?style=for-the-badge" alt="Syncs every morning">
  <img src="https://img.shields.io/badge/your_commits-stay_put-2ea44f?style=for-the-badge" alt="Your commits stay put">
  <img src="https://img.shields.io/badge/forks-stay_clean-0e8a9e?style=for-the-badge" alt="Forks stay clean">
</p>

<p align="center">
  <b>Fork a repo once. Wake up with it already up to date.</b>
</p>

---

## What it is

A daily sync for every fork you own. Upstream moves, and your fork is already caught up by morning. The fork itself stays clean: no extra commit, and nothing that counts as your contribution.

```mermaid
flowchart TD
  A[Every morning at 11:13 IST] --> B[Every fork you own]
  B --> C{Commits of your own?}
  C -->|No| D[Caught up with upstream]
  C -->|Yes| E[Left alone and flagged]
  D --> F[A summary you can actually see]
  E --> F
```

## What it can do

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Caught up by morning</b><br><br>
      Every day at 11:13 AM IST, each fork moves forward with upstream. A fork from yesterday is included on its own.
    </td>
    <td width="50%" valign="top">
      <b>Your work stays</b><br><br>
      A fork that already has commits of your own is left untouched and flagged. Only the default branch moves. Other branches and tags stay as they are.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>Only your forks are written</b><br><br>
      Upstream is read, never pushed to. Nothing extra lands on the fork, and nothing counts as your contribution.
    </td>
    <td width="50%" valign="top">
      <b>You hear back</b><br><br>
      One monthly summary, and one alert if the token is missing, expired, or short a scope. A problem stays inside the run. No red-X email. A long quiet stretch cannot switch it off.
    </td>
  </tr>
</table>

<br>

| | Before | After |
|---|---|---|
| New commits on upstream | Open each fork and click Sync | Already on your fork by morning |
| A fork you created yesterday | Easy to forget | Picked up on the next run |
| A fork with your own commits | Risk of wiping them | Left alone, and flagged for you |
| Proof it worked | None | A monthly email, plus a summary of the run |

| | Meaning |
|---|---|
| ✅ | In sync with upstream |
| 🔶 | Your fork has its own commits, so it was left as it is |
| ⚠️ | Could not sync |
| ⏭️ | Skipped |

## Set it up

**1. Create a token**

A [classic personal access token](https://github.com/settings/tokens/new) with the **`repo`** and **`workflow`** scopes. A fine-grained token works too: all repositories, Contents read and write, Workflows read and write.

**2. Save it in this repo**

**Settings → Secrets and variables → Actions → New repository secret**

| Name | Value |
|---|---|
| `SYNC_TOKEN` | the token |

**3. Stay watching**

Keep **Issues** on, and stay **Watching** this repo. That is how the monthly report and the token alert reach you.

**4. Clear old copies**

If a fork still has its own `sync.yml`, delete that file.

To skip a fork, add a variable named `SYNC_EXCLUDE`. Example: `my-experiment,owner/other-fork`.
