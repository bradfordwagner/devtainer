---
name: bw-session
description: Set up a multi-repo work session (git worktrees on one branch, beads tracker, tmux window) with the `sessions` shell function. Use when the user says "set up a session", "start a session for", "new session", or hands over a work item or task to begin in its own session.
---

Set up a session with `dots/shell/sessions.sh`. Session model and all flags: `~/dotfiles/docs/sessions.md`.
This skill only sets up the session. Do not start the work itself.

## 1. Get the task

- **Work item reference** (ticket ID, issue URL, `BW-412`, `#40`): fetch its title and description.
  Use whatever issue tool this session has: an issue-tracker MCP server (work uses one),
  `gh issue view <n> -R <owner/repo>` for GitHub. If no tool can read it, ask the user to paste it.
- **Free-text task**: use it as given.

## 2. Pick the session name

- Kebab-case, lowercase, short. Prefix with the work-item ID when there is one: `bw-412-vault-auth`.
- No `/`. `new` uses the name as the branch (plus `SESSIONS_BRANCH_PREFIX` if set).
- Never name it after a tool-owned namespace (`renovate`, `dependabot`). Git cannot hold `renovate` beside `renovate/*`.
- `ls ~/sessions/<name>`: if it exists, add repos to it (step 4, `add`) instead of making a new one.
- If the work belongs on an existing branch (the work item or user names one), use `adopt` (step 4).

## 3. Resolve the repos

Repos live under `~/workspace/github/<group>/<repo>` (groups: `bradfordwagner`, `ansible`, `k8s`, `go`, `helm`, `terraform`, ...).

```bash
find -L ~/workspace -maxdepth 4 -name .git -prune 2>/dev/null | sed 's|/\.git$||'
```

- Match repos the task names, then repos the task clearly implies (a role named in the ticket, a chart, a module).
- Read a candidate's README or grep it when the match is not obvious.
- Pass the main checkout path, never a path under `~/sessions/`.
- **Every repo matched by name**: proceed.
- **Any repo inferred, or more than one candidate for a name**: ask the user with AskUserQuestion before creating anything. Show the session name and full repo list in the question.

## 4. Create

Always run through `zsh -c` with `SESSIONS_SWITCH=0`. `~/.zshenv` loads `sessions`, and `SESSIONS_SWITCH=0` keeps the user's tmux view where it is.

```bash
SESSIONS_SWITCH=0 zsh -c 'sessions new <name> <repo-path> [<repo-path>...]'
SESSIONS_SWITCH=0 zsh -c 'sessions add <name> <repo-path> [<repo-path>...]'      # existing session
SESSIONS_SWITCH=0 zsh -c 'sessions adopt <branch> <repo-path> [<repo-path>...]'  # existing branch; session = branch with / -> -
```

Never call `sessions` without the name and repo args: the bare forms open fzf and hang.

If the output says `SESSIONS_INIT_HOOK=... is not a defined function - skipped`, tell the user: the machine-local session setup did not run, because the hook is not defined in a file `~/.zshenv` sources.

On failure, quote the shortest decisive line and stop. Do not retry with different names or delete anything. Common causes:
- `fetch failed in <repo>`: network or auth. The user fixes it, then re-run the same command.
- `<ref> blocks <branch>`: a branch-name conflict. Ask the user for another name.
- `<name> is incomplete`: some repos were added. Fix the cause, then run `add` with the missing repos.
  After an incomplete `new`, also run `sessions reinit <name>`: `new` stopped before the tmux window, and `add` never makes one.
- `already checked out`: the branch is checked out in the original repo or another session.

## 5. Report

Give the user, briefly:
- Session dir `~/sessions/<name>`, the branch, and each worktree created.
- The tmux window: `sessions:<name>` (switch with `tmux switch-client -t '=sessions:<name>'`).
- The work-item link, if any, so it can go in the first prompt of the new session.
