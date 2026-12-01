# Corgi · Worktrees for Herdr

<p align="center"><img src="docs/screenshots/hero.webp" width="100%" alt="Corgi Worktrees: the panel with Not pushed and Changed this week, and a repo's history drawn as a tree" /></p>

<p align="center"><sub>✓&nbsp;Free,&nbsp;MIT &nbsp;·&nbsp; ✓&nbsp;Runs&nbsp;locally,&nbsp;never&nbsp;fetches &nbsp;·&nbsp; ✓&nbsp;herdr-app&nbsp;0.1.16+</sub></p>

Part of [Corgi](https://github.com/saefty/herdr-corgi), a set of Herdr mods that plug into each other.

Two views for Herdr. A side panel lists every git checkout under your code folders, including the worktrees agents
work in, and shows which of them hold work that exists only on this machine. A history view draws one repo's
history with a colored lane per branch and branch names that never wrap, where `git log --graph` in a terminal
draws its lines from characters. Both read git on your disk and nothing else: they never fetch and never write to
a repo.

Every picture on this page is the real app in a test window with invented repos and data from `demo/`.

## What it does

### Find work that is only on this machine

**Which of my checkouts hold work that is only on this machine?** The panel answers in two short lists, newest
first, with one sentence on top that counts them.

![The panel on the right of a Herdr window: 4 repos not pushed, 5 checkouts changed this week, the older rest folded](docs/screenshots/lists.webp)

- "Not pushed" lists every repo with commits that are only on this machine, with the branch and how many commits;
  a branch that was never pushed counts too.
- "Changed this week" lists the checkouts with uncommitted changes to tracked files from the last seven days.
- Agents' worktrees are listed with their repo and marked "agent worktree", so three commits on
  `agent/fix-timeouts` do not stay behind when the worktree is removed. Old leftovers are folded away below, with
  a count and the reason.

### Branch card

**Which branches can go, and where do I open them?** ▸ on a row opens the repo's branch card: every
local branch against main, with its pull request, its worktree and a link to your editor.

![The branch card of orbit-api: agents' worktrees with "VS ↗" links, a stack of two pull requests, two branches marked "merged, can go", and "IntelliJ ↗ ▾" for the Maven project](docs/screenshots/branch-card.webp)

- Each branch shows ahead and behind as bars, its age, its worktree and its pull request (draft, open, merged);
  branches stacked on each other are indented. "merged, can go" appears only with proof: its pull request is
  merged and the branch is still that pull request's head, or its upstream is gone.
- "VS ↗" or "IJ ↗" opens a checkout in VS Code or IntelliJ IDEA (Cursor and Zed too). A Maven or Gradle project
  gets IntelliJ, anything else and every worktree VS Code; ▾ or a right click offers the others, and a pick is kept
  per repo.
- "History ↗" opens the repo's history with this branch picked, "Open space ↗" goes to its space.

### History view

**What happened on this branch?** The history view draws a repo's history: a colored lane per branch, a dot per
commit, round bends where branches fork and merge, and merged history folded until you click it.

![The history of atlas-platform: branches as colored lanes, pull request marks, folded merged history and a picked commit's details below](docs/screenshots/history.webp)

- Long branch names lose their middle, never their ends, and never wrap; chips show the pull request and whether
  the remote branch is on the same commit.
- A click on a commit shows its message, author, date and changed files; "Open diff ↗" runs `git show` in a pane.
- Pick Branches, This branch or All commits, and filter on subject or branch name.

## Details

Other things the panel does:

- **Go to the checkout.** A click on a row goes to the space that is open on that checkout, or opens one.
- **Open a worktree in your editor.** Point at a row and a short link appears at its end: "IJ ↗" opens that
  checkout in IntelliJ IDEA, "VS ↗" in VS Code. The branch card (▸ on a row) has the same link with the editor's
  full name, and one for each branch that is checked out in another worktree. The ▾ next to a link, or a right
  click on a row, offers the other installed editors; what you pick is kept for that repo, separately for its
  main checkout and for its worktrees.
- **A narrow pane.** Below 560 px the history view drops the hash and the author and sets the lanes closer
  together.
- **Branches that can go.** "merged, can go" appears only with proof. Ancestry alone is not proof: after a squash
  merge, git still sees the branch as unmerged.

Everything it does, in detail:

- Three lists: **Not pushed** (commits only on this machine), **Changed this week** (tracked files touched in the
  last 7 days), **Older or untracked only** (folded: older changes, only untracked files, only behind, only a
  stash, no remote at all). One sentence at the top says how many of each.
- Rows keep the repo's name whole and say the branch, the pull request, the age and, with contexts, the context.
  Marks: `↑3` commits not pushed, `↓2` to pull (as of the last fetch), `●4` changed tracked files, `?7`
  untracked, `⚑1` stash entries, `◧` a space is open there.
- A repo and its worktrees count as one repo; a repo with many unpushed worktrees shows its newest and one line
  for the rest.
- The branch card (▸ on a row): one `git for-each-ref` for that repo only. Branches stacked on each other are
  indented. "History ↗" opens the history view with the row's branch picked, "Open space ↗" goes there.
- The history view: one row per commit. On the left a lane per branch in a color of its own (always the same for
  that branch), a dot per commit, a round bend where branches fork and merge; HEAD and the picked branch are drawn
  stronger. Then chips for branches and tags (`feat/x ⇄ origin` when the remote branch is on the same commit, the
  pull request, `⧉` for a branch checked out in another worktree), the subject with its Conventional Commit type
  tinted, the short hash, the author's initials and the age. Long branch names lose their middle, never their ends,
  and never wrap; the full name is in the tooltip.
- Three ways to look: **Branches** (every local branch against the base, merged history folded), **This branch**
  (one branch and the base), **All commits** (everything, nothing folded). A filter narrows to commits whose
  subject or branch names contain the text.
- A repo with more branches side by side than fit sets its lanes closer together; beyond sixteen the lane area
  rolls sideways ("lanes 1–16 of 23 ◂ ▸"). Nothing is cut off.
- "History ↗" for a repo whose history is already open goes to that tab instead of opening another.
- A click on a commit shows its message, author, date and changed files with their line counts; "Open diff ↗" runs
  `git show` in a terminal pane. A click on a branch chip goes to that branch's space or worktree, on a pull
  request mark to the pull request. Arrow keys move, Enter opens, Esc closes.
- The history lists the newest 400 commits at first ("Load more" doubles it), from one `git log`.
- **Open in your editor.** A checkout's folder opens in VS Code or IntelliJ IDEA (Cursor and Zed too): "IJ ↗" or
  "VS ↗" on the row the pointer is on, "IntelliJ ↗ ▾" in the branch card next to "Open space ↗" and in the history
  view's head. A branch that is checked out in a worktree opens that worktree; a commit's file opens in the
  checkout when the commit is on the checked-out branch and the file is still there. The editor is suggested:
  a Maven or Gradle project (or one with `.idea/`) gets IntelliJ, anything else VS Code, a worktree VS Code
  (IntelliJ would import the project there and write `.idea/` into it), a file goes by its ending. ▾ or a right
  click has the other installed editors; a pick there is kept for that repo, separately for its main checkout and
  for its worktrees, and shared with PR review. A worktree whose folder is gone says "Worktree removed" and
  offers the project's folder. One process per click, none to find the editors.
- "All" lists every checkout by folder, clean ones included: the first 60, and 60 more with each "Show 60 more".
- Drag a checkout's row onto a terminal and its folder's path is typed there, quoted and without Enter. The same
  goes for a changed file in a commit's details, when that file is in the checkout now. A click still does what
  it did.
- The panel starts as few processes as it can. Starting a process is what costs time (a quarter of a second each on some machines), so git
  is asked as rarely as possible: one small helper reads from files which checkouts changed since their last
  `git status`, one process for all of them, and git runs only for those. What was known is kept across app
  starts, so the list is there at once. All checkouts are checked when the panel opens and on ↻; while it stays
  open, only the ones in use (a space or a terminal in them, or changes from the last day) every five minutes; a
  watch on the `.git` of the repos in use (32 at most) reports commits and pushes right away. A repo that is no
  longer in use gives its watch back, and while the panel is hidden only repos with a space keep one.
- Other mods can add pull request marks, split the list by context (work and personal, say), read the number of
  repos that are not pushed for a button, and find the listed checkouts in Go to. Without any of them the panel
  works on its own.

## Works with

Worktrees, [Go to](https://github.com/saefty/herdr-corgi-goto) and [PR review](https://github.com/saefty/herdr-corgi-pr-review) each work alone. Installed together, they plug into each other:

- With **Go to**, the checkouts that need a look show up there ("orbit-api · feat/login-flow, 3 not pushed") and
  Enter takes you to the space.
- With **PR review**, a click on a pull request mark opens that pull request in PR review. The marks themselves come from a
  provider: any mod that knows your pull requests can publish them. The editor you pick for a repo in one of the
  two is the editor in the other.
- **Your own mod** can publish pull requests, tell which checkout belongs to which of your setups, and show the
  count in a bar. [PROVIDERS.md](mods/worktrees/PROVIDERS.md) has the shapes.

## Files

- `mods/worktrees/`: the mod. `main.js` is the panel and `history.js` the history view; `model.js`, `status.js`
  and `graph.js` (lanes, folds) are the logic without any UI, each with its tests. `probe.py` is the helper
  that reads which checkouts changed. `editor.js` (the editors and the rules, with its test; the same file as in
  PR review) and `editor-view.js` are "Open in your editor".
- `RECIPE.md`: the brief to build it from scratch.
- `demo/`: an invented setup for the screenshots.

## Requirements

A mod can't install programs. Everything the panel runs is on a developer machine already:

| Program | Needed for | macOS | Linux |
|---|---|---|---|
| `git` 2.24 or newer | everything: status, branches, the history pane (a commit's details use `--end-of-options`, which came with 2.24) | `brew install git` (or Xcode's) | `sudo apt install git` |
| `git` 2.41 or newer (optional) | the bars in the branch card (ahead of and behind main); an older git lists the branches without them | `brew upgrade git` | your distribution's newer package |
| `find` | finding checkouts | part of macOS | part of findutils |
| `python3` (optional, standard library only) | `probe.py`, the helper that tells from files which checkouts changed. Without it every check starts one `git status` per checkout (and one `stat`): the same list, but about a quarter of a second per checkout on machines where starting a process is slow | part of Xcode's tools, or `brew install python` | `sudo apt install python3` |
| `less` (optional) | "Open diff ↗" in the history view: git's pager keeps the pane open; without it the pane closes at once | part of macOS | `sudo apt install less` |
| An editor (optional): VS Code, IntelliJ IDEA, Cursor or Zed | the "Open in your editor" links; without one there are no such links | the app in `/Applications` or `~/Applications` (`brew install --cask visual-studio-code`, `brew install --cask intellij-idea`); JetBrains Toolbox installs there too. On macOS the app is enough, the `code` and `idea` command line tools are not needed | the editor's command line tool in `/usr/bin`, `/usr/local/bin`, `/snap/bin`, `~/.local/bin` or `~/bin`: `code` (`sudo snap install code --classic`), `idea` or `idea.sh`, `cursor`, `zed` |
| `open` (macOS) | starting the editor: a file opens through the editor's own link (`vscode://file/…`, `idea://open?…`), a folder with `open -a`. Also a pull request mark's click, when no other mod takes it: the pull request's `https://` address opens in the browser | part of macOS | not used |
| `xdg-open` (Linux, optional) | a pull request mark's click, when no other mod takes it: the pull request's `https://` address opens in the browser. Without it such a click does nothing | not used | `sudo apt install xdg-utils` |

It needs no network, no `gh` and no login. Pull request marks come from other mods, not from a program here.
The demo scripts (`demo/`) also use `node` and `ffmpeg`; the mod doesn't.

## Install in three steps

<table>
<tr>
<td align="center" valign="top" width="33%"><h3>1</h3><b>Add the mod</b><br /><sub>With <a href="https://github.com/saefty/herdr-corgi">Corgi</a>: <code>corgi enable worktrees</code>. By hand: copy <code>mods/worktrees</code> to <code>~/.config/herdr-app/mods/</code>. There are no keys to merge.</sub></td>
<td align="center" valign="top" width="33%"><h3>2</h3><b>Say where your code is</b><br /><sub>It looks in <code>~/code</code>, <code>~/src</code>, <code>~/projects</code> and <code>~/dev</code>. Other folders: <code>roots</code> in <code>worktrees.config.json</code> (below).</sub></td>
<td align="center" valign="top" width="33%"><h3>3</h3><b>Open it</b><br /><sub><code>herdr-app do mod.open --name worktrees</code> opens it as a window. To dock it, add a block to a layout of yours (below).</sub></td>
</tr>
</table>

Or tell your agent: `Read ~/.config/herdr-app/AGENTS.md, then add this mod: https://github.com/saefty/herdr-corgi-worktrees/tree/main`

By hand, step by step: copy `mods/worktrees` to `~/.config/herdr-app/mods/`, then run
`herdr-app check ~/.config/herdr-app/mods/worktrees`. The mod does not dock itself anywhere.

**As a window:** bind a free key of yours to `mod.open:worktrees` in `~/.config/herdr-app/keys.json`. The same key
closes it. This repo ships no key, so nothing of yours is rebound. Use the window or a docked block, not both:
each copy checks the repos on its own.

**Docked:** add `{ "id": "worktrees", "type": "block", "content": { "mod": "worktrees" } }` to a layout you own.
In a copy of Herdr's main layout (`herdr-app do layout.clone '{"name":"main","as":"mine"}'`) the right column's
stack `panel-body` is the place: add the block to its `children`, then show it with
`herdr-app do layout.select --stack panel-body --child worktrees` and `herdr-app do layout.show --id panel`.
The panel is made for 380 px and works from about 280 px.

## Settings

`~/.config/herdr-app/worktrees.config.json` (optional; these are the defaults):

```json
{
  "roots": ["~/code", "~/src", "~/projects", "~/dev"],
  "worktreeRoots": ["~/.herdr/worktrees"],
  "prune": ["node_modules", "build", "dist", "target", ".venv", ".terraform"],
  "depth": 4,
  "max": 500,
  "weekDays": 7,
  "goto": true,
  "editors": []
}
```

`roots` are the folders searched for git checkouts and `depth` how deep. `worktreeRoots` are folders whose
checkouts are marked "agent worktree". The folder Herdr's New worktree creates checkouts in is searched too,
without a setting here: the mod reads `"worktrees": { "directory": … }` from Herdr's `settings.json`
(`~/.herdr/worktrees` when it is not set). Worktrees made before you changed that folder stay listed as long as
their folder is under one of the roots; any other worktree of a listed repo shows in its branch card and its
history, which ask git where each branch is checked out. `"worktreeRoots": []` lists no agent worktrees. `prune`
are folder names never entered. `max` caps the list, `weekDays` is what "this week" means, and `goto: false` keeps the checkouts out of
Go to. `editors` adds editors of your own to "Open in your editor", or an editor in a place the mod does not look
in: `{ "id": "nvim", "name": "Neovim", "folder": ["my-terminal", "-e", "nvim", "{dir}"], "file": ["my-terminal", "-e",
"nvim", "+{line}", "{file}"] }`; each is a program with its arguments, never a shell line. `"dryRun": true` is for
trying the mod out in a second Herdr home: an editor link starts nothing and notes the program and its arguments in
the mod's storage (`data/worktrees/store*.json`, key `opened`). A file named `editor.dry-run` in that Herdr home
does the same. After a change press ↻ in the panel.

## Customize

Without touching code:

- **Where it looks:** `roots`, `depth` and `prune` in `worktrees.config.json`, and Herdr's own worktree folder
  (`worktrees.directory` in Herdr's `settings.json`).
- **What "this week" means:** `weekDays`.
- **Keys:** every click has a command (`worktrees.refresh`, `worktrees.show:all`, `worktrees.expand:<repo>`, …);
  the list is in [PROVIDERS.md](mods/worktrees/PROVIDERS.md#4-commands).
- **A key for "open this project in my editor":** `worktrees.editor` opens the checkout the focused pane is in.
  Add a line to `~/.config/herdr-app/keys.json`, under `"global"`: `"cmd-shift-e": "worktrees.editor"`. It works
  while the panel is on screen.
- **More editors:** `editors` in `worktrees.config.json`.

If you change the code itself, `corgi update` keeps your edits: Corgi merges your version, the old release and the new
one. `corgi diff worktrees` shows what you changed.

## Limits

- It never runs `git fetch`. "Behind" and a gone upstream are as fresh as your last fetch, and the panel says so.
- It never writes: no push, commit, stash or branch delete. You act in the repo's space.
- The history view is for reading: no checkout, rebase or cherry-pick from it. A commit git did not list (beyond
  "Load more") leaves its lane open at the bottom.
- An editor link only starts the editor: no checkout, no stash, nothing written. Opening a folder in an editor
  can run that project's code (tasks, extensions); the links only open checkouts that are on your machine already.
- `worktrees.editor` from a key needs the panel on screen: a mod's command reaches no copy that is hidden.
- Whether IntelliJ's link counts lines from 0 or from 1 was not tried by hand yet; it is one number in
  `editor.js` (`LINE_BASE`). The panel itself opens files without a line.
- "Not pushed" looks at the branch each checkout has checked out. Other branches with local commits show in the
  branch card.
- The count for a bar is live only after the panel was shown once since the app started. While the panel is
  hidden it follows the repos that have a space; the others are counted again when the panel is back on screen.
- A checkout nobody uses is checked when the panel opens and on ↻, not in between: the header says "as of 13:40
  (all 13:05)" then.
- The helper misses one case: a new untracked file two or more folders below any tracked folder, inside a
  folder that existed before and held only ignored files. Shift-click on ↻ asks git for every checkout.

## Tests

`node --test mods/worktrees/test_model.mjs mods/worktrees/test_graph.mjs mods/worktrees/test_editor.mjs` and `python3 mods/worktrees/test_probe.py`

## For mod authors

How to publish pull requests, contexts and read the count from your own mod: [PROVIDERS.md](mods/worktrees/PROVIDERS.md).

## License

MIT
