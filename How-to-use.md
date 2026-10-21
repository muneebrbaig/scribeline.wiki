# How to use

## Install

```bash
git clone https://github.com/muneebrbaig/scribeline ~/projects/skills/scribeline
ln -s ~/projects/skills/scribeline ~/.claude/skills/scribeline
ln -s ~/projects/skills/scribeline/agents/scribeline-publisher.md ~/.claude/agents/
ln -s ~/projects/skills/scribeline/agents/scribeline-evidence.md ~/.claude/agents/
```

You need `python3`, `git`, and `gh` or `glab` signed in for each account you use.

## Ask for a page or a ticket

Say what you want in plain words: "write up this QA run on the wiki", "file this as an issue". Claude then:

1. Resolves the account and profile for the current repo.
2. Drafts the page or ticket in chat.
3. Waits for your approval.
4. Publishes and checks the result.

## See which account it picks

Run the resolver by hand any time:

```bash
python3 scripts/resolve.py --path . --check
```

<details>
<summary>📷 Screenshots (1)</summary>

| Resolver output for a sample repo |
|---|
| <img src="images/scribeline-resolver-output.png" alt="Resolver output for a sample repo" width="600"> |

</details>

`status` is one of:

- **resolved**: go ahead.
- **unresolved**: the skill could not tell which login to use, so it asks you and offers to remember the answer.
- **blocked**: the login cannot reach the repo, for example because the account is suspended. The skill stops and says why. It never switches to another account on its own.

## How it chooses the account

In this order:

1. `.git/info/scribeline.json` in your clone: `{"login": "alice", "profile": "acme"}`.
2. The SSH alias in the remote. `git@github.com-alice:acme/app.git` resolves to `alice` when `~/.ssh/config` has a `Host github.com-alice` entry.
3. Owner rules in `~/.config/scribeline/accounts.json`.

`gh` commands run with a per-call token, so your other terminals keep their active account.

## Share conventions with your team

| Layer | File | Holds |
| --- | --- | --- |
| Your clone | `.git/info/scribeline.json` | login, profile |
| The repo | `.scribeline.json` | profile name and conventions, never a login |
| Your machine | `~/.config/scribeline/` | `accounts.json` and your profiles |

On the first run in a repo, the skill asks whether to add `.scribeline.json` for the team or keep everything local. It writes the file and shows it. You do the commit.

## Write a profile

Copy `references/profile-template.md` to `~/.config/scribeline/profiles/<name>.md` and fill in what applies: tone, spelling, severity labels, page names and rules like "never mention contract scope". Bind it to repos in `accounts.json`:

```json
{ "profiles": { "acme/*": "acme" } }
```

## What a QA page looks like

A run report opens with a bottom line, then a table of every finding, then one section per finding with what we saw, why it matters and a suggested direction.

<details>
<summary>📷 Screenshots (1)</summary>

| Sample findings table |
|---|
| <img src="images/scribeline-sample-findings.png" alt="Sample findings table" width="600"> |

</details>

## Troubleshooting

- **"Repository not found" on a GitHub wiki.** The wiki repo does not exist until someone creates the first page in the web UI. Create a stub page, then retry.
- **A call returns 401, 403 or 404.** The account may have lost access. Run the resolver with `--check` and read `access.reason`.
- **Wrong account on a push.** Use the repo's SSH alias in the remote. A plain `git@github.com:` URL uses whichever key your machine offers first.
