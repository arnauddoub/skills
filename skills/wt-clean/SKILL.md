---
name: wt-clean
description: Remove git worktrees safely. Invoked as /wt-clean [name] — with a name, removes that worktree; without arguments, sweeps the disposable ones (clean, pushed, no live session), orphaned locks and prunable entries, and stops orphaned dev stacks. Also use when the user asks to clean up or remove worktrees ("nettoie fix-auth", "supprime les worktrees obsolètes").
argument-hint: "[nom]"
---

# /wt-clean

Closing a pane never removes its worktree — cleanup is always explicit, via this skill. Rules: literal absolute paths; `git -C <path>`, never `cd && git`.

## With a name

1. Resolve the path (`git -C <root> worktree list --porcelain`; worktrees live under `<root>/.claude/worktrees/`).
2. **Its pane**: naming a worktree is the decision to end its session. `~/.claude/scripts/wt-pane.sh --close <path>` first stops its `<name>-dev` pane with Ctrl+C (`wt-dev.sh --stop`), closes its stack's tabs in the shared automation Canary (urls on `<slug>.localhost` or `*.<slug>.okeiro.local`: they belong to the session this ends), then closes every pane whose program runs in the worktree (its labels are free text, so panes are found by directory): that kills the `claude` in it, or the bare shell left after it. Then check **session alive** (sweep step 3): still alive — a session outside Rex — → stop and say so. `locked`? Verify the recorded pid is dead (`ps -p <pid>`), then `git -C <root> worktree unlock <path>`.
3. Dirty check: `git -C <path> status --porcelain`. Uncommitted changes → show them and ask before `remove --force`.
4. **Its own stack**: first stop its dev pane, `wt-dev.sh --stop <name>` (Ctrl+C, then close): a running watch-build re-creates files after removal, and a supervisor closed without Ctrl+C dies leaving its services on their ports. A native stack (`bun lune`) can still leave such orphans: `bun lune status --json` lists them under `orphans`, with the stack `id`; stop this worktree's with `kill <pid>` (SIGTERM). Never `lune down`: it stops the shared Postgres and every stack of the machine. A worktree may also run its own Docker stack (containers whose `com.docker.compose.project.working_dir` label is `<path>`). Tear it down before removing the directory — the repo's teardown command (e.g. `bun run down`), run **from `<path>` and nowhere else**: `cd <path> && pwd` must print `<path>` in the same command, because the working directory picks the stack, and a teardown usually wipes that stack's data directories too. Never read a teardown command's `--help` by running it; read its source. No stack → skip.
5. `git -C <root> worktree remove <path>` (`--force` only after the step 3 confirmation).
6. Branch: delete without asking when nothing is unpushed — `git -C <path> rev-list --count @{u}..HEAD` is `0`, or the PR is merged. Use `-D`: a squash-merged or review branch never passes `-d`. Say that the remote branch remains. No upstream, or an unpushed commit → ask.

## Without arguments: sweep

1. `git -C <root> worktree prune`, then list the directories under `<root>/.claude/worktrees/` that are no longer registered: prune drops the entry, never the files. Report each with its size.
2. For each worktree except the main checkout, report: branch, dirty?, unpushed commits (`rev-list --count @{u}..HEAD`), PR state, session alive?
3. **Session alive** = a live `claude` whose cwd is the worktree: for each pid of `ps -axo pid=,comm= | awk '$2=="claude"{print $1}'`, `lsof -a -p <pid> -d cwd -Fn`. Per pid: `lsof -c claude` comes back empty and every session looks dead. Not `pgrep -f claude`, which silently misses processes, and not the Rex pane: it outlives `claude`, and a session outside Rex has none.
4. Auto-remove, and list as done: clean + nothing unpushed + dead session. Tear its stack down first (step 4 of *With a name*), close its Rex pane (step 2), then delete the local branch with it (`-D`), saying the remote branch remains.
5. Propose and wait: anything dirty, carrying an unpushed commit, with no upstream, or with a live session (approving one runs *With a name*, which closes its pane and ends that session) — and the leftover directories from step 1, which git no longer knows and may hold uncommitted work.
6. **Orphaned stacks**, stopped without asking and listed as done: running `/wt-clean` is the go. Lune processes that outlived their `lune up` (`bun lune status --json` → `orphans`, from the main checkout), whatever their stack, the main checkout's included: their supervisor is dead, so nothing else will stop them, and they hold ports a stack may be given. `kill <pid>` (SIGTERM), never `-9`, then rerun the status until `orphans` is empty. Then compose projects whose `com.docker.compose.project.working_dir` is under `<root>/.claude/worktrees/` but no longer exists (`docker ps -a --format '{{.Label "com.docker.compose.project"}} {{.Label "com.docker.compose.project.working_dir"}}'`): remove them with `docker rm -fv` and `docker rmi`, selected by project label — the directory is gone, so there is nothing to `cd` into and no teardown command to run.

**Pushed is what makes a worktree disposable:** `/wt-review` and `/wt-open` branches carry commits from the start, so only an unpushed commit marks work a removal would lose.
