# Changelog

The changes of each release of herdr-fork. The workflow release-pr writes this file.

## [v2026.12.2](https://github.com/owpac/herdr-fork/releases/tag/2026.12.2)

### Build and CI

- **deps:** bump the owpac group across 1 directory with 3 updates ([#20](https://github.com/owpac/herdr-fork/pull/20))
- push the release tag with the token of the GitHub App ([#22](https://github.com/owpac/herdr-fork/pull/22))

## [v2026.12.1](https://github.com/owpac/herdr-fork/releases/tag/2026.12.1)

### Build and CI

- release with the workflows of owpac/actions, and Dependabot each week ([#17](https://github.com/owpac/herdr-fork/pull/17))
- **deps:** bump the actions group across 2 directories with 1 update ([#19](https://github.com/owpac/herdr-fork/pull/19))

## [v2026.11.12](https://github.com/owpac/herdr-fork/releases/tag/2026.11.12)

### Features

- --title is the Claude Code session name of the agent ([#14](https://github.com/owpac/herdr-fork/pull/14))

## [v2026.11.11](https://github.com/owpac/herdr-fork/releases/tag/2026.11.11)

### Bug fixes

- install.sh downloads the release binary when the checkout is the commit of the tag ([#13](https://github.com/owpac/herdr-fork/pull/13))

### Documentation

- remove the origin of the build and release method ([#11](https://github.com/owpac/herdr-fork/pull/11))

## [v2026.11.10](https://github.com/owpac/herdr-fork/releases/tag/2026.11.10)

### Features

- fork the Claude Code or Codex session of a pane
- name a fork [F<n>] <title of the conversation>
- show the errors of a fork in a popup
- fork an agent into the workspace of a worktree ([#5](https://github.com/owpac/herdr-fork/pull/5))
- the command worktree names the tab of the agent ([#6](https://github.com/owpac/herdr-fork/pull/6))

### Bug fixes

- harden the fork against odd session IDs, titles and slow agents
- **install:** stop at each failed step, and check the checksum tool first
- fork Codex without its shared daemon
- refuse the fork of a Claude session without a conversation
- a --model of the other kind of agent acts as inherited ([#7](https://github.com/owpac/herdr-fork/pull/7))

### Documentation

- install a tag, and tell that the fork numbers come back
- link the herdr and Codex issues of the Codex daemon

### Build and CI

- release each push on main with the version YYYY.M.N
- tag a release only after its builds
- install the tools with mise, and check the shell scripts
- update the actions and the crates with Dependabot
- **deps:** bump actions/download-artifact
- a release pull request writes the version and the changelog, like mise ([#9](https://github.com/owpac/herdr-fork/pull/9))

### Other

- list the local files to copy to a new worktree ([#4](https://github.com/owpac/herdr-fork/pull/4))
