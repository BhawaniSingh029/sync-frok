# 🔄 Fork Sync

> Fork once, forget forever. Every fork you own stays up to date with its upstream — automatically, every day.

One small GitHub Actions workflow, living in this repo, keeps **all** your forks in sync. Your forks need no workflow file of their own, so they stay clean: **0 commits ahead**, no extra files, nothing that looks like your contribution.

---

## ✨ What it does

- 🌅 **Daily sync**: every day at 11:13 AM IST (05:43 UTC), every fork in your account is pulled up to date with its upstream.
- 🆕 **New forks join automatically**: fork a repo today, and it's part of tomorrow's sync. Nothing to configure.
- 🛡️ **Safe by default**: if a fork has commits of your own, it is left untouched and flagged for you. Nothing is ever pushed to anyone else's repo.
- 📬 **Monthly report**: once a month you get an email (via a GitHub issue) listing every fork and its status.
- 🔑 **Token alerts**: if your token is missing, expired, about to expire (within 14 days) or lacks a scope, you get one alert, which closes itself once fixed.
- 🔕 **No failure spam**: the run never fails, so GitHub never sends you failure emails.
- ♾️ **Never falls asleep**: it re-enables itself every run, so GitHub's 60-day inactivity rule can't switch it off.

---

## 🚀 Setup (one time, ~5 minutes)

1. **Create a private repo** on GitHub (e.g. `fork-sync`). It must *not* be a fork itself.
2. **Push this folder** to it:
   ```bash
   git remote add origin https://github.com/<your-username>/fork-sync.git
   git push -u origin main
   ```
3. **Create a token**: [classic personal access token](https://github.com/settings/tokens) with the `repo` and `workflow` scopes.
4. **Save the token** in this repo: *Settings → Secrets and variables → Actions → New repository secret*, named `SYNC_TOKEN`.
5. **Clean up old per-fork workflows**: if any fork has its own `sync.yml`, delete it from that fork.
6. **Keep Issues enabled and watch this repo** (the default for your own repos), so the report and alert emails reach you.

That's it! 🎉 Pushing triggers the first run straight away; see the results in the **Actions** tab.

---

## 🎛️ Running it manually

Go to **Actions → Sync Forks → Run workflow**. Options:

| Option | What it does |
|---|---|
| `repos` | Sync only these forks, comma-separated (e.g. `public-apis,owner/repo`). Empty = all forks. |
| `force` | Reset the forks listed in `repos` to match upstream exactly. ⚠️ **Discards their own commits.** Ignored if `repos` is empty. |
| `dry_run` | Show what would happen without changing anything. |
| `send_report` | Send a report issue (and email) right now. |

---

## 🙈 Skipping some forks

Add a repository **variable** (*Settings → Secrets and variables → Actions → Variables*) named `SYNC_EXCLUDE`, with comma-separated fork names:

```
my-experiment,owner/other-fork
```

---

## 📊 Reading the report

| Icon | Meaning |
|---|---|
| ✅ | In sync with upstream |
| 🔶 | Needs attention: the fork has its own commits, so it was left untouched. Run manually with `repos` + `force` to reset it. |
| ⚠️ | Problem: upstream is gone or private, the token has an issue, or the branch is protected. |
| ⏭️ | Skipped: excluded, archived, or not a fork. |

---

## 📝 Good to know

- Only each fork's **default branch** is synced; other branches and tags are left alone.
- Only forks in your **personal account** are found automatically. For a fork inside an organisation, run manually and pass its full name in `repos` (e.g. `my-team/some-lib`).
- If upstream **rewrites its history** (force-push), your fork shows 🔶 until you reset it with `force`.
- GitHub can't notify on "new fork created", so a new fork is synced on the next daily run. It's already up to date when created, so nothing is lost.
- Very large repos get a 10-minute limit per git operation; if one times out, it's marked ⚠️ and the rest carry on.

---

## 🔒 Security

- The token can access all your repos, so keep this repo **private** and don't give others write access to it.
- The workflow only writes to **your own forks**, never to any upstream repo.
- It has no `pull_request` trigger, so outside code can never see the token.

---

<p align="center">Made with ❤️ so you never have to click <b>"Sync fork"</b> again.</p>
