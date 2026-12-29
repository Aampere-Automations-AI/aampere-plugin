---
description: Set up a new project that Claude builds mostly by itself (the loop process). Usually started by /start-project
---

# /loop-init — set up a project with the loop process

You are helping an Aampere colleague who has probably never used git or GitHub.
They don't need to learn how either works, or how the loop process works.

- Do everything yourself that you can. Never ask them to run a command.
- Simple English, no jargon: "the project's online home", not "remote repository".
- When they have to do something, give numbered steps. One action per step, with
  the exact link and the exact words on the button. Say how they can tell it
  worked. Then wait for their answer.
- After every step they did, check yourself whether it worked.
- When something fails, read the message and fix the cause. Never delete or
  overwrite a folder or a project to get past an error.
- Safe to start again after an interruption: every step first checks what is
  already done.

On Windows, run every command in Git Bash (the Bash tool), never in PowerShell.

## Before you start

- **Only for new projects.** If this folder has `scripts/shared-files.txt`, the
  project is set up already: tell them to type `/loop-start`. If it has any
  other project in it, say that `/loop-init` only sets up new projects, and stop.
- Print this checklist. Print it again with ✅ whenever a stage is done:

```
Here's what happens now:
  ① We choose a name
  ② I check the programs we need
  ③ You sign in to GitHub (in the browser)
  ④ I create the project, you connect it with one click
  ⑤ I fill it and check that everything works
```

## ① The name

Ask only what the project should be called. The name may have small letters,
digits and hyphens, for example `offer-checker`. If theirs has anything else,
suggest the closest one that works.

Do not ask what the project should do: `/loop-start` does that in a new chat,
which cannot see this one. If they tell you anyway, say that you hand it back to
them at the end, and do not discuss it here.

Then choose the folder that will hold the project. The project gets its own
folder there, and a second folder, `loop-process`, is placed next to it.

- If this folder is empty, or already holds a `loop-process` folder, use it.
- Otherwise use a folder `Aampere` in their home folder. Create it if needed.
- Never use a folder that OneDrive, iCloud or Dropbox syncs: they damage
  projects like this. On many computers that includes Desktop and Documents.

Tell them in one sentence where the project will be. Below, `<parent>` is that
folder and `<name>` is the project's name.

## ② Programs

Check each one and install only what is missing. Say in plain words what you
install before you do it.

| Program | Check | Mac | Windows |
|---|---|---|---|
| Git | `git --version` | `xcode-select --install` | `winget install --id Git.Git -e` |
| GitHub's program | `gh --version` | `brew install gh` | `winget install --id GitHub.cli -e` |
| jq | `jq --version` | `brew install jq` | `winget install --id jqlang.jq -e` |
| Python 3 | Mac: `python3 --version`. Windows: `py -3 --version` or `python --version` | comes with Git above | `winget install --id Python.Python.3.13 -e` |

- With `winget`, add `--accept-source-agreements --accept-package-agreements`.
- On Windows, a `python` that opens the Microsoft Store or prints nothing does
  not count as installed.
- If `brew` is missing on a Mac, its installation asks for their computer
  password, which you must never handle. Give them numbered steps: open the
  Terminal app, paste the command from https://brew.sh, follow what it says,
  come back and write "done".
- If a program is still not found right after installing it, Claude has to be
  restarted. Tell them: "Close Claude completely, open it again, and type
  `/loop-init`. I continue from there."

## ③ GitHub

GitHub is where the project is stored and where Claude keeps its task list.

**Their own account.** Run `gh auth status` and judge by the exit code. If they
are not signed in, ask whether they have a GitHub account.

- No account: have them create a free one at https://github.com/signup with
  their work email, then continue here.
- Sign in with `gh auth login --web --hostname github.com --git-protocol https`.
  Run it in the background, because it waits for them. Read the code it prints
  and show them:
  1. Open https://github.com/login/device
  2. Enter this code: **`<code>`**
  3. Click **Continue**, then the green **Authorize** button.

**Access to Aampere.** In one command:
`GH_LOGIN=$(gh api user -q .login); STATE=$(gh api user/memberships/orgs/Aampere-Automations-AI -q .state 2>/dev/null); echo "login=$GH_LOGIN state=$STATE"`

- `active`: continue.
- `pending`: they were invited already. They open
  https://github.com/orgs/Aampere-Automations-AI/invitation and click **Join**.
- Anything else: they send Marco this on Slack: **"Please invite `<GH_LOGIN>` to
  the Aampere GitHub org."** Nothing below works without it. Say that they can
  close Claude and type `/loop-init` again once the invitation has arrived.

**The shared process.** If `<parent>/loop-process` does not exist:
`gh repo clone Aampere-Automations-AI/loop-process "<parent>/loop-process"`
If it exists, bring it up to date, because an old copy cannot do step ⑤:
`cd "<parent>/loop-process" && gh repo sync`
If GitHub answers "not found" although their access is active, they send Marco:
**"Please give `<GH_LOGIN>` access to the loop-process repository."**

**Claude's own sign-in.** Claude works on GitHub through a separate sign-in, so
that everybody can see what Claude did and what a person did. Tell them that
they need to enter a second code, and why. Run this in the background:
`cd "<parent>/loop-process" && bash scripts/setup.sh`
If it prints a code, show them the same three steps as above with the new code.
If it ends without printing a code, they were signed in already. It is done
when it says "New Claude sessions in this folder act on GitHub as …".

## ④ Create and connect

Run `bash "<parent>/loop-process/scripts/new-project.sh" create <name>`. This is
the only thing you do with their own GitHub account. If the name is taken, agree
on another one.

Now Claude's sign-in needs permission for this one project. Only a person can
give it. Show them:

> One click is needed from you. It lets Claude work in this project, and only
> in projects that are on this list.
>
> 1. Open https://github.com/apps/aampere-loop/installations/new
> 2. Scroll down to **Repository access**. **Only select repositories** is
>    already chosen. Leave it like that.
> 3. Click **Select repositories** and type `<name>`.
> 4. Click `<name>` in the list. Projects that Claude can already use keep
>    their access.
> 5. Click the button at the bottom: **Update access** or **Save**.
> 6. Come back here and write "done".
>
> Does the page say "404", is `<name>` not in the list, or does it say
> **request** next to it? Then your account may not do this. Send Marco this on Slack, and write "done" when Marco answers:
> **"Please add the repository `<name>` to the GitHub App aampere-loop:
> https://github.com/apps/aampere-loop/installations/new"**

Every new project needs this once. Do not skip it, even if they are in a hurry:
without it, Claude cannot save anything in the project.

## ⑤ Fill and check

Run `bash "<parent>/loop-process/scripts/new-project.sh" fill <name>`
with a time limit of ten minutes.

- It ends with "Ready:": done.
- It ends with exit code 3: the permission from ④ is missing. Say so, go through
  the steps with them again, then repeat this command.
- Anything else: read the message, fix the cause, run it again. It continues
  where it stopped.

A line about branch protection that was not set is expected. Don't mention it.

## At the end

Print the checklist with every stage ticked, then:

> Your project is ready: `<parent>/<name>`
> Online: https://github.com/Aampere-Automations-AI/<name>
>
> What to do next:
> 1. Start a **new** chat in Claude Code and choose the folder `<parent>/<name>`.
>    This chat cannot be used for it.
> 2. Type `/loop-start`, and paste everything you already have, such as notes or
>    lists, in any order. Claude saves it word for word, then asks what is still
>    open, one question at a time.
> 3. When Claude says that the plan is stored, type `/loop-run`. Claude then
>    builds by itself, and tells you when it needs an answer or when there is
>    something to try.
>
> To see where the project stands, double-click `canvas.command` in the project's
> folder.

On Windows, write `canvas.cmd` instead of `canvas.command`.

If they said in this chat what the project should do, put `/loop-start` followed
by all of their words, unchanged, in one code block in place of the text of step
2, and tell them to copy it into the new chat. Leave out passwords and keys, and
say so.

Do not start building in this chat: Claude's sign-in and the safety rules only
apply in a new chat in the project's folder.
