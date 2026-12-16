# Plan: one Fleet

The work to turn fleetwatch, git-fleetlog, fleetdrop and fleetdoctor into one
family that shares a list of machines and a folder layout, while each stays
usable alone. Decided 2026-10-28.

## Picking up work in a new session

1. Read this file, [HOSTS.md](HOSTS.md) and [CONVENTIONS.md](CONVENTIONS.md).
2. **Status lives only in the table below.** Take the first `todo` whose
   dependencies are `done`, unless the user names one. Set it to
   `in progress` before starting.
3. Each task names its repository. Work there, run its `./tests/run`, and
   commit there in the repository's usual style.
4. When a task is finished, set it to `done` here with the commit, and commit
   this file.
5. Something not foreseen goes under [Later](#later), not into the current
   task.

The checkouts are in `~/Projects/Personal/`. On the machine they are
developed on, the installed tools are links to these checkouts, so a change
is live there as soon as it is made: move that machine's files for a tool in
the same task. Rolling out to the author's own
machines (task 14) needs their names and roles, which are kept out of this
repository on purpose (it may go public).

## Decisions

- **One list of machines**, `~/.config/fleet/hosts`, in the format of
  [HOSTS.md](HOSTS.md). The tools' own lists go: `~/.config/fleetwatch/hosts`,
  `~/.config/git-fleetlog/hosts`, `~/.config/fleetdrop/hosts`, and the
  machine list in fleetdoctor's config.
- **One layout**: `~/.config/fleet/<word>/config.toml`, with cache and state
  in `fleet/<word>/` under the XDG cache and state folders. Settings are TOML
  in every tool.
- **No compatibility code for the old paths.** The author is the only user,
  so each tool switches to the new paths outright, and the rollout (task 14)
  moves the files on each machine.
- **Git repo state belongs to fleetlog.** Fleetwatch drops its `repo`
  setting and column and sticks to machine health. fleetlog shows where
  work was left; fleetdoctor's repo check sticks to the dotfiles being out
  of step (task 16).
- **Names**: `omarchy-fleetwatch` becomes `fleetwatch`, `git-fleetlog`
  becomes `fleetlog` (with `git-fleetlog` kept as a link, so `git fleetlog`
  works). Plugin ids stay as they are. git-whoami keeps its name and is not
  a Fleet tool.
- **fleetdoctor stays its own tool, trimmed, not merged into fleetlog.**
  Decided 2026-11-11 after the trial (task 15): it found drift before the
  author did, so it stays, but the repo findings that repeat fleetlog become
  a setting (task 16). fleetlog stays read-only. A merge (`fleetlog drift`,
  `fleetlog fix`) can be looked at again later; it is not planned.
- **No marketplace listings for now.** Decided 2026-12-16: the tools are
  released as tagged versions on GitHub and installed from there. The
  Omarchy marketplace's review rejects agent instruction files in an
  installable plugin, and the author wants to keep the agent buttons and
  their guides as they are.
- **Shared format, not shared code.** Each tool keeps its own parser for the
  hosts file. No tool depends on another being installed.

## Status

| # | Task | Repo | Depends on | Status |
| --- | --- | --- | --- | --- |
| 1 | Push fleetdoctor to a private GitHub repo | fleetdoctor | | done |
| 2 | fleetdoctor tests pass with shellcheck installed | fleetdoctor | | done 1438929 |
| 3 | shellcheck warnings in fleetdrop and git-whoami | fleetdrop, git-whoami | | done 98848cc, a7264d1 |
| 4 | This repo on GitHub, private until task 17 | fleet | | done |
| 5 | fleetdrop: shared hosts, `fleet/drop/` | fleetdrop | 4 | done 275e14d |
| 6 | Fleetwatch: drop the `repo` setting and column | omarchy-fleetwatch | | done 68dc4e0 |
| 7 | Fleetwatch: shared hosts, `fleet/watch/`, TOML | omarchy-fleetwatch | 4, 6 | done 6e53579 |
| 8 | fleetlog: shared hosts, `fleet/log/`, TOML | git-fleetlog | 4 | done fff31d5 |
| 9 | fleetdoctor: shared hosts as its machine list, `fleet/doctor/` | fleetdoctor | 1, 2, 4 | done c05bd18 |
| 10 | fleetdoctor spec: git state is fleetlog's, Fleetwatch section | fleetdoctor | 6, 9 | done b611d11 |
| 11 | Rename the repositories | all | 5, 7, 8 | done 3f273ef, d81209a, f00cde8, 526b8be |
| 12 | fleetlog: `fleetlog` command, `git-fleetlog` link | fleetlog | 8, 11 | done e1ed22b |
| 13 | "Part of Fleet" line, topics, CI for fleetlog | all | 11 | done 239213a, 151c9fe, bdcc589, a5ee19e |
| 14 | Roll out to the author's machines | dotfiles, all | 5, 7, 8, 9, 12 | done 1d43463 (dotfiles), adbbbd8 |
| 15 | fleetdoctor live run, two weeks of use, then decide | fleetdoctor | 9, 10, 14 | done 372dacd, 58cf5cf |
| 16 | Trim fleetdoctor: where work was left is a setting | fleetdoctor | 15 | done 88f7751, ff27565 |
| 17 | Releases: Fleetwatch v0.1.0, this repo public | fleetwatch, fleet | 14 | done db742e6 |

## Tasks

### 1. Push fleetdoctor to a private GitHub repo

It has 60 commits and exists on one laptop only.

- Create `Frestina/fleetdoctor`, **private**, with `gh` as Frestina (see
  `~/Projects/Personal/CLAUDE.md`). Push `main` over ssh (`github-personal`).

Done when `git status -sb` shows `main...origin/main` and the repo is private.

### 2. fleetdoctor tests pass with shellcheck installed

`./tests/run` skipped shellcheck until it was installed, and now fails on
false positives: SC2088 on deliberate literal `"~/"*` patterns, SC2209 on
`state=file`, SC2218 on the `git` wrapper defined after
`unset $(git rev-parse --local-env-vars)` (deliberately before it).

- Silence them where they occur, with a one-line `# shellcheck disable=`
  and the reason, or in a `.shellcheckrc` for SC2088 if it is everywhere.
  Fix any warning that is real.

Done when `./tests/run` passes.

### 3. shellcheck warnings in fleetdrop and git-whoami

SC2209 on `MODE=file` (fleetdrop) and `url_scheme=file` (git-whoami). Quote
the value. Done when `shellcheck -S warning` is quiet on both scripts.

### 4. This repo on GitHub, private until task 17

Create `Frestina/fleet`, private, and push. Before it goes public, check that
nothing here names the author's machines or other account.

### 5. fleetdrop: shared hosts, `fleet/drop/`

- Read `~/.config/fleet/hosts` as in HOSTS.md: `#` comments anywhere, extra
  columns ignored, this machine by `uname -n` or its short form.
- Create it when missing, with the header from HOSTS.md and this machine,
  never replacing one (`noclobber`).
- Settings in `~/.config/fleet/drop/config.toml`: `ssh_options = "..."` (a
  quoted TOML string). Read just that key in bash.
- README: setup steps, settings, uninstall, and drop "See also"'s symlink
  advice (the list is shared now).

Done when sending a clip to another machine works with only the new files.

### 6. Fleetwatch: drop the `repo` setting and column

Git repo state is fleetlog's. Remove the `repo` setting, its collection in
the far-side script, the column in the table, the folded repo lines in the
popup, `repo_vs_upstream`, their tests, and the repositories in the demo and
`preview.png` (retake with `demo/run`). README: the settings table and "What
it checks". Point to fleetlog in one line for those who want repo state.

Done when `./tests/run` passes and the popup shows no repo lines.

### 7. Fleetwatch: shared hosts, `fleet/watch/`, TOML

- `HOSTS_FILE` is `fleet/hosts`, created as in HOSTS.md. `is_local` matches
  the short hostname too.
- Settings in `fleet/watch/config.toml`, read with `tomllib`;
  `examples/config` becomes `examples/config.toml`, every line commented.
- Cache in `~/.cache/fleet/watch/`, dismissed items in
  `~/.local/state/fleet/watch/`. Honour the XDG variables.
- `--uninstall` removes the `fleet/watch/` folders, and `fleet/hosts` only
  when no other tool's folder is left in `~/.config/fleet/`, after asking.
- QML: the Machines and Settings buttons open the new files.
- Agent guides (`docs/AGENT_SETUP.md`, `AGENT_EXPLAIN.md`) and README: new
  paths.

Done when `./tests/run` passes and the widget works with only the new files.

### 8. fleetlog: shared hosts, `fleet/log/`, TOML

- Machines from `fleet/hosts`. Remove the Fleetwatch fallback and its own
  hosts file. `[machines]` in its config adds machines only fleetlog reads;
  `skip` leaves listed ones out, by label.
- Settings in `fleet/log/config.toml`, read with `tomllib`, same sections as
  now (`main`, `folders`, `machines`, `exclude`, `identity`).
- Cache `~/.cache/fleet/log/`, weekly recap in `~/.local/state/fleet/log/`.
- Uninstall, panel buttons, agent guides, README, SPEC.md: new paths.
- Timers keep working: their units call the command by absolute path, so
  check them after the change.

Done when `./tests/run` passes and a recap reads every machine from the new
files.

### 9. fleetdoctor: shared hosts as its machine list, `fleet/doctor/`

- The machines are `fleet/hosts`, by label. Remove the machine list from
  `config.toml`. Per-machine rules keep using labels.
- Remove ticket 010's check (its list against Fleetwatch's hosts) and the
  hosts import in `init`. `init` creates `fleet/hosts` when missing, as
  HOSTS.md says, and asks for no machine list.
- Config in `fleet/doctor/config.toml`, results and state in
  `~/.local/state/fleet/doctor/`, cache in `~/.cache/fleet/doctor/`.
- Spec, tickets and README: new paths. The README says what it does now, not
  "not built yet".

Done when `./tests/run` passes.

### 10. fleetdoctor spec: git state is fleetlog's

The spec's Fleetwatch section has Fleetwatch showing git ahead/behind and
fleetdoctor judging it. Rewrite it: Fleetwatch shows no git state;
fleetlog shows where work was left; fleetdoctor's repo check is about the
setup repo (dotfiles) only, until the merge. Ticket 022 (section in
Fleetwatch's popup) becomes: findings in fleetlog's panel, after task 16.

### 11. Rename the repositories

- On GitHub: `omarchy-fleetwatch` to `fleetwatch`, `git-fleetlog` to
  `fleetlog`. GitHub redirects the old names.
- Local folders to `~/Projects/Personal/fleetwatch` and `.../fleetlog`; update
  each `origin`. Check `~/.claude` project folders and any links into the old
  paths (`~/.local/bin`, plugin links, systemd units).
- READMEs, manifests' URLs, agent guides and specs: the new names.

### 12. fleetlog: the `fleetlog` command

`bin/fleetlog` is the command; `install.sh` links both `fleetlog` and
`git-fleetlog`. Help text, README, timers' units and the panel use
`fleetlog`.

### 13. "Part of Fleet" line, topics, CI

The README line from CONVENTIONS.md in fleetwatch, fleetlog and fleetdrop,
the `fleet-tools` topic on each repository, and fleetlog gets Fleetwatch's
`ci.yml` adapted (push it over ssh: the gh token has no `workflow` scope).

### 14. Roll out to the author's machines

On each machine: pull the renamed tools, move the old files to the new paths
(`hosts` once, as a `fleet` stow package in the dotfiles), reinstall timers,
`omarchy restart shell` where a plugin runs, delete the old folders, and
check each tool runs. The machines, their roles and what runs where are in
the assistant's memory, not here.

Since task 11 the checkouts are `~/Projects/Personal/fleetwatch` and
`.../fleetlog`: on a machine that still has the old folder names, move them,
set `origin` to the new URL, and repoint the `~/.local/bin` and plugin links
before reinstalling timers (their units name the checkout's path). A plugin
installed from GitHub keeps working through GitHub's redirect, but reinstall
it from the new URL. The dotfiles still name the old paths and URLs (the
README's plugin table, a comment in `bindings.lua`).

Since task 12 fleetlog's timers are `fleetlog-weekly`, `-retry` and
`-notify`, and the new code does not know the old `git-fleetlog-*` units.
On each machine, run `git-fleetlog timers remove` **before** pulling, then
after the pull `install.sh` (it links `fleetlog` and `git-fleetlog`) and
`fleetlog timers install main|viewer`.

Stow the `fleet` package with `stow --no-folding fleet`. Without it, stow
links the whole `~/.config/fleet` folder into the dotfiles when it does not
exist yet, and every tool's own `fleet/<word>/` folder would then be written
into the dotfiles repository.

fleetlog's viewers fetch the weekly recap from
`~/.local/state/fleet/log/` on the main machine since task 8, so `latest`
and the weekly notification fail on an updated viewer until the main
machine's state is moved too. Do the main machine first.

Fleetwatch's `preview.png` still shows the repo lines removed in task 6.
Retake it with `demo/run` (it needs the popup's screen region, so do it with
the author at the screen).

### 15. fleetdoctor live run, then decide

Ticket 023 in fleetdoctor, on the real machines, then two weeks of use.
023 waits for ticket 025: `notify = "auto"` still means "Fleetwatch's badge"
where Fleetwatch is installed, a badge that will not be built, so such a
viewer would get no notifications. 025 is done (cf322bb). 023 is done
(372dacd): the README, and the live run on 2026-10-30, every scenario
passing, recorded in fleetdoctor's `docs/ACCEPTANCE.md`. It found two bugs,
fleetdoctor tickets 026 and 027. Fleet doctor now runs on the author's
machines with its timers; the two weeks of use end on 2026-11-13.
Decide with the spec's own test: did it show drift before the author found
it by accident? Record the decision here.

**Decided 2026-11-11: keep it, trim it, don't merge.** It passed the test:
broken links in `~/.local/bin` on two machines (old Python versions, and a
tool removed by hand) were news to the author when fleetdoctor reported
them. "Behind another machine" from a commit the main machine's clone
lacked (ticket 030) fired on a real event, a day before fleetlog could say
the same, though that one was set up on purpose. Unreachable runs from a
viewer that was offline stayed silent (029). The noise came from two
deliberate changes: a machine reinstalled, and the dotfiles restructured,
which left the config's `only` rules describing the old layout. And
uncommitted dotfiles were news again at every edit, since that finding's
fingerprint is a hash of the changes. That last part, uncommitted and
unpushed work, is what fleetlog already shows, so it becomes a setting
(task 16). A merge would triple fleetlog, end its rule that it never
changes a repo, and still needs the panel design (fleetdoctor's backlog);
the evidence did not ask for that.

**Notifications, decided 2026-11-11: no setting.** News once on every
viewer with the notification timer did not bother the author, and leaving
the timer off a machine already keeps news off it.

Decide at the same time whether fleetdoctor needs a setting for which machines
show notifications. Since ticket 031 news goes out once on every viewer, with
no setting, and the author is trying that until 2026-11-13. Leaving the
notification timer off a machine already keeps news off it, so a setting would
have to add something to that.

### 16. Trim fleetdoctor: where work was left is a setting

fleetdoctor keeps its repo check for the dotfiles. Behind, diverged,
detached or no upstream is the setup out of step, and it stays, with
`git.pull-ff`: fleetlog shows "behind" too, but weekly and with no fix.
Uncommitted changes and unpushed commits are where work was left, which
fleetlog shows. They become a setting on a `[[repo]]` rule that turns them
off and leaves the rest of the check on. It is on by default, so nothing
changes until the author turns it off. Removing the `[[repo]]` rule still
turns off the whole check.

In the fleetdoctor repo, as tickets with its reviewer:

- The setting: spec (Config, Built-in checks), `init`'s proposed config,
  tests, README.
- The spec's Fleet tools and Notifications sections stop saying it merges
  into fleetlog: no `fleetlog drift`, no panel section, and `notify =
  "auto"` and `badge` lose "until the merge".
- The backlog items that waited on the merge: the panel question goes,
  and `fleetdoctor uninstall` (Fleet's conventions) becomes a ticket.

On the author's machines, after the tickets: the config's `only` rules
follow the restructured dotfiles, shown as a diff before it is written.

Done 2026-11-11. fleetdoctor ticket 033 (88f7751) is the setting,
`local_work` on a `[[repo]]` rule, on by default, in the spec, `init`, tests
and README. The spec's Rejected section now holds the merge into fleetlog,
and nothing says "until the merge". Ticket 034 (ff27565) is `fleetdoctor
uninstall`. The same day the main machine's `only` rules were rewritten to
follow the dotfiles, with a backup of the old config beside it.

### 17. Releases

Fleetwatch's acceptance record, preflight and v0.1.0 tag (its
`docs/RELEASE.md`), then this repo goes public.

Fleetwatch 608b57d went in for this release: a warning for a full runtime
dir, `?` and "couldn't check" for a check that could not run, and an error for
a report cut off partway. The acceptance record has to cover them. The popup
was checked with fictional machines on 2026-10-30, the broom included; a real
machine filling up has only been seen in the terminal. The other health checks
are the kindling idea Fleetwatch features, after the tag.

Fleetwatch 15b17e0 went in as well: a machine's pending updates in the popup,
behind an arrow on its stats line, with `fleetwatch --updates` for the full
list and an agent button that asks whether to update now. The acceptance record
has to cover it too. The author used all of it on the real machines on
2026-11-01, with pacman, yay and apt. `preview.png` doesn't show the arrow yet:
retake it with `demo/run` before the tag.

Done on 2026-12-16 for Fleetwatch: `preview.png` retaken with the arrow
(e11606d), the acceptance record (db742e6, on e11606d) and a README line
that a vertical bar shows no count. Tag `v0.1.0` is pushed, CI passed, and
the release workflow made a draft release with the source archive and notes.
The release was published the same day, and this repo made public after a
check of its files, history and authors for the author's machines and
accounts.

## Later

- git-whoami: a small test script for remote parsing and key matching. It
  blocks every commit when it misfires.
- The Python floor. fleetlog and fleetdoctor say 3.11; the author's machines
  run 3.14, which evaluates annotations lazily, and fleetlog's first CI run
  (3.12) found tests that only loaded on 3.14 (bdcc589). fleetdoctor has no
  CI at all. A 3.11 job, or CI for fleetdoctor, would catch the next one.
- fleetdoctor's tests fail where `python3` is a mise shim: the tests give
  child processes their own `HOME` or XDG folders, and the shim then refuses
  the user's mise config as untrusted. Fleetwatch run that way fails the
  same. They pass with the system Python first on
  `PATH`.
- Fleetwatch on a vertical bar: a warning shows only in the tooltip, since
  there is no room for the count and the icon turns urgent only for a
  problem. A warning colour on the icon would show it.
- A shared `ssh_options` in `~/.config/fleet/` if repeating it in each tool
  gets annoying. Not before: every shared file is a promise to keep.
