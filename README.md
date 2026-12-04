# herdr-fork

A [herdr](https://herdr.dev) plugin that forks the Claude Code or Codex session of the focused pane into a new split or a new tab.

The fork gets a new session ID. The original conversation stays in its pane, unchanged. Use a fork to try another approach, or to ask a side question, without a change to the main conversation.

## Actions

| Action | Result |
|--------|--------|
| `herdr-fork.right` | Fork into a new split on the right of the pane |
| `herdr-fork.down` | Fork into a new split below the pane |
| `herdr-fork.tab` | Fork into a new tab of the workspace |

The fork starts in the folder of the agent. It gets 2 names:

| Name | Example | Where |
|------|---------|-------|
| Title: `[F<n>] <title of the conversation>` | `[F1] Parser fix` | The session name of Claude Code (prompt box, `/resume`, terminal title), and the label of a fork in a tab |
| herdr agent name: `f<n>-<title in lowercase>` | `f1-parser-fix` | `herdr agent prompt`, `wait` and `read`. herdr accepts only `[a-z][a-z0-9_-]`, 32 characters or less |

The forks of one conversation get the numbers 1, 2, 3...: the first number that no live agent uses. A fork of `[F1] Parser fix` is `[F2] Parser fix`: it belongs to the same conversation.

A number becomes free when its fork closes: the next fork can get it again. Thus 2 closed conversations can have the same title in `/resume`.

| Agent | Fork command |
|-------|--------------|
| Claude Code | `claude --resume <session ID> --fork-session --name <fork title>` |
| Codex | `codex fork --no-daemon <session ID>` |

herdr types the command in the shell of the new pane, so your shell aliases of `claude` and `codex` apply. If the plugin cannot fork, a small popup gives the reason: press a key to close it. If the popup cannot open, a herdr notification gives the reason.

A session without a message has no conversation to fork: send a first message to the agent, then fork. Claude Code gives the session ID to herdr at the start, but it writes the conversation only after the first message. Before the fork, the plugin looks for the file `<session ID>.jsonl` in `~/.claude/projects/` and in `$CLAUDE_CONFIG_DIR/projects/`. The plugin runs with the environment of herdr: if you set `CLAUDE_CONFIG_DIR` only for Claude Code, also set it for herdr. Codex gives the session ID to herdr only after the first message.

### Codex and its shared daemon

Codex 0.166 runs its sessions on a shared background server, the daemon. The daemon runs the hooks of Codex with the environment of the pane that started the daemon. Thus the herdr hook gives the session ID to this other pane, and herdr knows no session in the pane of Codex. herdr tracks the problem in [herdrdev/herdr#4649](https://github.com/herdrdev/herdr/issues/4649), and Codex in [openai/codex#48500](https://github.com/openai/codex/issues/48500).

Start Codex with `codex --no-daemon` in a herdr pane. For example, add this line to `~/.zshrc`:

```zsh
[[ -n "$HERDR_ENV" ]] && alias codex='codex --no-daemon'
```

The plugin starts each Codex fork with `codex fork --no-daemon`, so a fork can fork again. A Codex brief (`worktree --brief`) gets no `--no-daemon`, only `--model` if a model applies: the alias adds `--no-daemon`, and Codex refuses it twice. Without the daemon, `codex agents` does not show the sessions of herdr, and a session stops when its pane closes.

## Fork into a worktree

An orchestrator agent can fork its conversation into the herdr workspace of a git worktree, or start a new agent there. herdr installs each version of the plugin in a new folder: find the binary with `herdr plugin list`.

```sh
fork="$(herdr plugin list --plugin herdr-fork --json | jq -r '.result.plugins[0].plugin_root')/bin/herdr-fork"
"$fork" worktree --path <worktree> --agent <name or pane> [--name <agent name>] [--title "<title>"] [--model <model>] [--prompt "<task>"]
"$fork" worktree --path <worktree> --brief --name <agent name> [--title "<title>"] [--agent <orchestrator>] [--kind claude|codex] [--model <model>] [--prompt "<task>"]
```

- **Fork** (`--agent`, without `--brief`): the new agent gets the conversation of `--agent`. Use it for a task that needs the discussion: a hard task, a design, a plan.
- **Brief** (`--brief`): a new agent without conversation. Give the context in the task, for example in a Beads task that the prompt names. With `--agent`, the new agent takes the kind and the model of this orchestrator.

The settings `agentic_mode` and `agentic_model` (see [Configuration](#configuration)) give the mode and the model. `--model` comes before `agentic_model`. A `--model` of the other kind of agent (for example `sonnet` for a Codex brief) acts as `inherited`: Codex cannot start with a model of Claude.

The command:

1. Opens the workspace of the worktree, in the group of the workspace of its project, without the focus. If the workspace is open (for example by a `post-start` hook of wt), the command uses it.
2. Takes the shell of the workspace if it is its only pane, without agent. Else it opens a new tab.
3. Starts the fork of the conversation of `--agent` (as the actions), or a new agent with `--brief`.
4. Sends `--prompt`, if given. If the prompt fails, the error gives the pane of the agent, which runs: send the task again with `herdr agent prompt`.

`--title` gives the label of the tab of the agent (default: `--name`, or the title of a fork). It is also the session name of a Claude Code agent, and can have spaces. Send a message to this agent with this session name. Without `--title`, the session name is `--name`, or the title of the fork. herdr commands always use the agent name (`--name`). A Codex agent has no session name. If the command takes the shell of the workspace, it also renames the tab of this shell. `--path` can be a subfolder of the worktree. A `--name` that a live agent has stops the command before it opens a tab. If the agent does not start, the command closes the tab that it opened.

The command sends no report to the orchestrator. At the end, the agent follows the skill `report` of owpac/prompts: it writes its result in the Beads task, then sends a message to the orchestrator. herdr shows the user when the agent is done.

It prints a JSON object: `{"agent", "title", "pane_id", "workspace_id", "mode", "model", "model_source"}`. `model` is `null` for the default model of the agent. `model_source` is `option`, `setting`, `inherited` or `default`. Without `--name`, a fork gets the names of the actions (`[F<n>] <title>`, `f<n>-<title>`). An agent name follows the rule of herdr: `[a-z][a-z0-9_-]`, 32 characters or less.

If the agent waits for an answer before the prompt (for example the trust of a folder of a new repository), the command fails with the pane and the command to send the task later.

## Configuration

`config.toml` in the config folder of the plugin (`herdr plugin config-dir herdr-fork`):

```toml
# The model of a fork of the actions right, down and tab (default: "inherited").
manual_model = "inherited"   # "inherited" | "default" | a model, for example "sonnet"

# The model of an agent of the command worktree (default: "auto").
agentic_model = "auto"       # "auto" | "inherited" | "default" | a model

# Fork or brief for the command worktree (default: "auto").
agentic_mode = "auto"        # "auto" | "fork" | "brief"
```

| Model value | Model of the new agent |
|---|---|
| `inherited` | The model of the last answer of the forked agent (or of the orchestrator of a brief, with `--agent`). The plugin reads it in the session file: for Claude Code, the requested model, so `opus[1m]` keeps its context of 1 million tokens. If it cannot, the agent uses its default model. |
| `auto` | The model that the orchestrator gives with `--model`. Without `--model`: as `inherited`. For the actions, no orchestrator chooses: as `inherited`. |
| `default` | The default model of Claude Code or Codex. |
| a model | This model. A model of the other kind of agent (for example `sonnet` for a Codex fork) acts as `inherited`. |

With `agentic_mode = "fork"` or `"brief"`, the command refuses the other mode, with the reason. With `"auto"`, the orchestrator chooses.

An agent runs the command from its pane, without `HERDR_PLUGIN_CONFIG_DIR`: the plugin then asks `herdr plugin config-dir herdr-fork`. A value that the plugin cannot read writes a warning, and the default applies.

## Life of a fork

A fork is an independent conversation. The plugin keeps no link and no state between the fork and the original conversation.

- To close a fork, close its pane. The conversation stays on the disk: `claude --resume "[F1] Parser fix"` opens it again.
- In a worktree, the observer of the plugin herdr-worktrunk closes an idle fork after the merge of its pull request, then removes the worktree. Its notification gives the command that resumes the fork.
- After a restart of herdr, the herdr integration resumes the fork with its own session ID.
- The agent deletes its old conversations itself (for Claude Code: the setting `cleanupPeriodDays`).

## Requirements

- herdr 0.9.0 or later, on macOS or Linux.
- The herdr integration of each agent: `herdr integration install claude` and `herdr integration install codex`. The integration gives the session ID of the agent to herdr. For Codex, see [Codex and its shared daemon](#codex-and-its-shared-daemon).

## Installation

Install a release: give its tag, from the [releases](https://github.com/owpac/herdr-fork/releases) page.

```sh
herdr plugin install owpac/herdr-fork --ref 2026.11.1
```

The install downloads the release binary for your machine, and checks it with the `SHA256SUMS` file of the release. If the release has no binary for your machine, the install builds the binary with cargo (Rust 1.88 or later).

Without `--ref`, herdr installs the last commit of `main`. If this commit is not a release commit, the install builds with cargo.

To update, install the tag of the new release. `herdr plugin update` fetches the same tag again.

## Keybindings

Add `[[keys.command]]` entries to `~/.config/herdr/config.toml`, then run `herdr server reload-config`:

```toml
[[keys.command]]
key = "prefix+ctrl+d"
type = "plugin_action"
command = "herdr-fork.right"
description = "fork the agent into a split on the right"

[[keys.command]]
key = "prefix+ctrl+shift+d"
type = "plugin_action"
command = "herdr-fork.down"
description = "fork the agent into a split below"

[[keys.command]]
key = "prefix+ctrl+t"
type = "plugin_action"
command = "herdr-fork.tab"
description = "fork the agent into a new tab"
```

From a shell, `herdr plugin action invoke right --plugin herdr-fork` forks the focused pane. The binary also takes a pane: `bin/herdr-fork right --pane w1:p2`.

## Development

```sh
git clone https://github.com/owpac/herdr-fork
cd herdr-fork
mise install                                    # Rust and shellcheck of mise.toml
HERDR_FORK_BUILD=source sh scripts/install.sh   # build bin/herdr-fork with cargo
herdr plugin link "$PWD"
```

`herdr plugin link` does not run the build step: run `scripts/install.sh` again after each change. The checks of the CI:

```sh
cargo fmt --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
shellcheck scripts/*.sh .github/actions/release-build/*.sh
```

## Release

A release comes from the pull request "chore: release YYYY.M.N". The version is `YYYY.M.N`: the month in UTC, and the number of the release in this month (for example `2026.11.1`). The month has no leading zero, because Cargo and herdr read the version as SemVer.

The reusable workflows of [owpac/actions](https://github.com/owpac/actions) do the release. The workflows `release-pr`, `release-merge` and `release` of this repository call them at a pinned commit.

1. After each push on `main`, and each day, the workflow `release-pr` looks for commits after the last release. If it finds commits, it writes the next version in `VERSION`, `herdr-plugin.toml`, `Cargo.toml` and `Cargo.lock`. [git-cliff](https://git-cliff.org) writes all of `CHANGELOG.md` again, from the release tags and the conventional commits.
2. The workflow pushes the branch `release`, and opens or updates its pull request.
3. In this pull request, the workflow `release` builds the binaries for Linux and macOS (`x86_64` and `aarch64`) with the action `.github/actions/release-build`. It writes `SHA256SUMS`, and keeps these files as a candidate. A commit that changes only the documentation keeps the candidate, with no new build.
4. Merge this pull request to release, or let the workflow `release-merge` merge it each day at 19:00 UTC. `release-merge` merges only if all the checks pass and if the pull request is on the head of `main`. To stop the releases, convert the pull request to a draft. `main` gets the version: the marketplace of herdr.dev shows it.

   Merge the pull request yourself only when it is on the head of `main`. If `main` has a newer commit, wait for `release-pr`: it updates the pull request. If not, the release commit gets a different key, and the release finds no candidate.
5. The workflow `release` pushes the tag on the release commit. Then it publishes the files of the candidate in the GitHub release of the tag, with no new build.

If a release does not complete, read [Recover a failed release](https://github.com/owpac/actions#recover-a-failed-release) of owpac/actions.

Install a tag, not a commit of `main`: `herdr plugin install owpac/herdr-fork --ref 2026.11.1`. A commit of `main` after the last release has no release binary, so `scripts/install.sh` builds with cargo.

The workflows `release-pr` and `release-merge` use the token of a GitHub App. A push, a pull request or a merge of `GITHUB_TOKEN` starts no workflow: the checks of the pull request and the workflow `release` do not start.

The workflow `release` pushes the tag with the token of the App. GitHub refuses a tag of `GITHUB_TOKEN` if a commit on `main` after the release commit changes a workflow file. See [GitHub refuses the tag](https://github.com/owpac/actions#github-refuses-the-tag) of owpac/actions.

The repository needs:

- the variable `RELEASE_APP_CLIENT_ID`: the client ID of the App,
- the secret `RELEASE_APP_PRIVATE_KEY`: a private key of the App.

The App has the permissions Contents, Pull requests and Workflows (read and write), and an installation on the repository. Without the permission Workflows, the workflow `release` stops before the tag.

## License

[MIT](LICENSE)
