# GitHub Job Ready: a skill for Claude

**Find out what a hiring manager sees on your GitHub, and fix it before they do.**

Claude reviews your profile and code, scores them, makes the improvements you approve, and tells you which job levels to apply for.

**Status:** early release. Expect rough edges.

## How it helps you

| If this sounds like you | What the skill does |
|---|---|
| "I don't know what employers think of my GitHub" | Scores eight areas out of 10, with the reason for each |
| "My best work doesn't stand out" | Writes your profile page and arranges pins around your target role |
| "My READMEs are empty or confusing" | Explains what each project does, how to run it and your part in it |
| "I might have leaked something" | Looks for keys, passwords and private material, including in old commits |
| "I can't show that my project works" | Adds tests and a small evaluation, and reports only measured results |
| "Should I apply for junior or mid roles?" | Compares your GitHub with your CV and suggests roles and CV fixes |

## How it works

```
Your CV + goals  →  Review and score  →  Risk check  →  Plan
                                                          ↓
                                                    You approve
                                                          ↓
      Job fit  ←  Report  ←  Check live profile  ←  Improve
```

| Step | You | Claude |
|---|---|---|
| 1 | Share your username, target role and CV | Asks what must stay private |
| 2 | Wait | Reviews your public profile and repos |
| 3 | Read the findings | Gives scores, risks and a list of changes |
| 4 | Approve, change or reject | Does nothing public without your yes |
| 5 | Sign in to GitHub yourself | Makes the approved changes |
| 6 | Check your profile | Re-scores it and reports what's left |
| 7 | Choose where to apply | Suggests roles, levels and CV fixes |

## How Claude decides

### 1. Can Claude make the changes?
```mermaid
flowchart TD
    A{Is a browser available?} -- No --> B[You get the text and steps to apply yourself]
    A -- Yes --> C[You sign in to GitHub yourself]
    C --> D{Is it the account you named?}
    D -- No --> E[Stop and check with you]
    D -- Yes --> F[Claude can make approved changes]
```

### 2. Should a project be featured?
```mermaid
flowchart TD
    A{Are you allowed to publish it?} -- "No or unsure" --> X[Not featured]
    A -- Yes --> B{Is the source code really there?}
    B -- No --> Y[Flagged as a gap to fix first]
    B -- Yes --> C{Does it fit your target role?}
    C -- Yes --> D[Featured, with your own part stated]
    C -- No --> E[Listed under other work]
```

### 3. What happens when a risk is found?
```mermaid
flowchart TD
    A[Risk found] --> B[Reported to you privately]
    B --> C{What kind?}
    C -- "Key or password" --> D[Revoke it. Deleting is not enough]
    C -- "Material you may not share" --> E[Do not feature it]
    C -- "Weak security or broken repo" --> F[Suggest a fix]
```

### 4. Does a change need your approval?
```mermaid
flowchart TD
    A{Public or hard to undo?} -- No --> B[Prepared as a draft for you to see]
    A -- Yes --> C[Claude shows the change, side effects and how to undo it]
    C --> D{Do you say yes?}
    D -- No --> E[Nothing changes]
    D -- Yes --> F[Applied, then checked on the live page]
```

### 5. How is the score worked out?
```mermaid
flowchart TD
    A[Eight areas scored 1 to 10] --> B[Weighted for your target role]
    B --> C{Secret or private material exposed?}
    C -- Yes --> D[Overall score capped at 5 until fixed]
    C -- No --> E[Weighted average, to the nearest half point]
```

### 6. Which job level fits?
```mermaid
flowchart TD
    A[GitHub and CV read together] --> B{Paid experience in this kind of work?}
    B -- "Little or none" --> C[Graduate, entry or junior]
    B -- Some --> D{Has owned features from start to release?}
    D -- "Not yet" --> C
    D -- Yes --> E{Has led system design and mentored others over several years?}
    E -- No --> F[Mid level]
    E -- Yes --> G[Senior]
```

Levels are a guide. Employers define them differently.

## What you get
- A before and after score
- A list of strengths, gaps and risks
- A clearer profile page and project READMEs
- Next steps in order of importance
- Suggested job titles and CV fixes

It does not invent experience or results, and it cannot promise interviews.

## What you need
- A Claude account with code execution turned on
- A GitHub account
- Your CV, plus any project summaries
- To let Claude make changes: a browser Claude can use, such as the one in the Claude desktop app or Claude in Chrome. Without one, Claude gives you the text and steps to apply yourself.

## Install
1. Download [`github-job-ready.zip`](github-job-ready.zip) (use "Download raw file"). Do not unzip it.
2. In Claude, open [Plugins](https://claude.ai/plugins), choose **Add**, then **Upload plugin**. It also accepts skill ZIPs.
3. If your account shows **Customize > Skills** instead, upload the ZIP there.
4. Check the skill is turned on.

On a work or school account, your administrator may need to allow this.

## Use
Start a new chat, attach your CV and write, for example:

> Use github-job-ready. My GitHub username is YOUR-USERNAME and I want junior back-end roles.

## Signing in
You sign in to GitHub yourself, in the browser or its sign-in prompt. **Never type a password, code or token into the chat.**

## Safety
- Read every change before you approve it, including file contents and visibility changes.
- Do not publish employer, client or university material without permission.
- If Claude reports a leaked key or password, revoke it. Deleting the file is not enough.
- Scores are a judgement, not a measurement, and do not promise interviews or offers.

## Feedback
Please tell us:
- Which kind of profile and role you tried
- Where Claude guessed or got a fact wrong
- Any change it made or proposed without clear approval
- Where you got stuck
- What the report was missing

Open an issue or message the owner. Do not include passwords, keys, your CV or private code in feedback. Maintainers: see [`test-cases.md`](github-job-ready/references/test-cases.md).

## Licence
[MIT](LICENSE)
