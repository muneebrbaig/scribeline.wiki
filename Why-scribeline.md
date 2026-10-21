# Why scribeline

Writing up a QA run or filing a ticket should take a few minutes of review, not an hour of setup. Today it takes longer, because each repo has its own voice, labels and page layout, and people who work across several repos also work across several accounts.

## Problem

Three things slow these write-ups down:

- **The wrong account.** One person can have a personal, a work and a client account on the same platform. A push or a post from the wrong one fails, or lands under the wrong name.
- **Style lives in people's heads.** The best page in a wiki sets the tone, the severity labels and the layout. Nobody writes that down, so the next page drifts.
- **Publishing has quirks.** GitLab wikis have no CLI command and take uploads in a specific form. GitHub wikis are a git repo that does not exist until someone creates the first page by hand. Each quirk costs a failed attempt the first time.

## Proposed direction

scribeline looks after those three things and leaves the writing to you and Claude.

<details>
<summary>📷 Screenshots (1)</summary>

| How scribeline picks the account, then publishes |
|---|
| <img src="images/scribeline-flow.png" alt="Account detection and publishing flow" width="700"> |

</details>

- **It finds the account from the repo.** The git remote names the host, and an SSH alias such as `github.com-alice` points to the login. A small script resolves this and prints the result without ever showing a token.
- **It loads the team's style from a profile.** A profile is one Markdown file with tone, spelling, severity labels, page names and hard rules. Teams keep their own profile private.
- **It drafts first.** Claude shows the page or ticket in chat. Nothing is published until you say so.
- **It publishes and checks.** After a yes, it creates the page, reads back the address, and confirms that every image and link resolves.

## Scope check

Covered:

- GitHub and GitLab, including wikis and issues.
- QA run reports, findings pages, product notes, bug and feature tickets.
- Several accounts on one machine, matched per repo.
- Helper agents on a smaller model for bulk uploads and for matching screenshots to findings.

Adjacent but not covered:

- Editing pull request or merge request descriptions.
- Other hosts such as Bitbucket, unless you map them in the config.
- Running the tests that produce the findings.

## Out of scope

- Storing tokens or passwords. The skill reads them from `gh` or `glab` at the moment of use.
- Committing or pushing your code. Wiki pushes happen only when you ask for a page.
- Shipping any team's private style. Profiles stay in your own config folder.
