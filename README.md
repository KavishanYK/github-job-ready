# GitHub Hiring Review: a skill for Claude

Claude reviews your GitHub as a hiring manager would, rates it, helps you improve it, and tells you which job levels fit.

**Status:** peer testing. Expect rough edges.

## What you need
- A Claude account with code execution turned on
- A GitHub account
- Your CV, plus any project summaries
- To let Claude make changes: a browser Claude can use, such as the one in the Claude desktop app or Claude in Chrome. Without one, Claude gives you the text and steps to apply yourself.

## Install
1. Download [`github-hiring-review.zip`](github-hiring-review.zip) (use "Download raw file"). Do not unzip it.
2. In Claude, open [Plugins](https://claude.ai/plugins), choose **Add**, then **Upload plugin**. It also accepts skill ZIPs.
3. If your account shows **Customize > Skills** instead, upload the ZIP there.
4. Check the skill is turned on.

On a work or school account, your administrator may need to allow this.

## Use
Start a new chat, attach your CV and write, for example:

> Use github-hiring-review. My GitHub username is YOUR-USERNAME and I want junior back-end roles.

Claude then:
1. Asks what must stay private and what you are allowed to publish
2. Reviews your public profile and scores it
3. Lists risks, privately
4. Proposes changes and waits for your approval
5. Makes the approved changes
6. Checks the live profile, re-rates it and reports
7. Suggests roles and levels, and CV fixes

## Signing in
You sign in to GitHub yourself, in the browser or its sign-in prompt. **Never type a password, code or token into the chat.**

## Safety
- Read every change before you approve it, including file contents and visibility changes.
- Do not publish employer, client or university material without permission.
- If Claude reports a leaked key or password, revoke it. Deleting the file is not enough.
- Scores are a judgement, not a measurement, and do not promise interviews or offers.

## Peer testing
Please tell us:
- Which kind of profile and role you tried
- Where Claude guessed or got a fact wrong
- Any change it made or proposed without clear approval
- Where you got stuck
- What the report was missing

Open an issue or message the owner. Do not include passwords, keys, your CV or private code in feedback. Maintainers: see [`test-cases.md`](github-hiring-review/references/test-cases.md).
