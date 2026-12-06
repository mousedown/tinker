# Little Tinker plugin

Hand Claude Code a list of tickets and come back to reviewed draft PRs. Each issue runs as its own native background Claude Code session, in its own worktree, and ends at a pushed branch and a draft PR that the worker has reviewed itself.

This folder is the Claude Code plugin: the `/tinker` and `/tinker:prepare` skills and the `tinker` worker agent. The skills launch workers through the `tinker` command, which the installer puts on your PATH along with the terminal view.

In Claude Code:

```text
/plugin marketplace add mousedown/tinker
/plugin install tinker@tinker
```

Then install the `tinker` command by following [Install](https://github.com/mousedown/tinker#install) in the main README.

See the [main README](https://github.com/mousedown/tinker#readme) for how it works, and [Privacy](https://github.com/mousedown/tinker#privacy) for what it reads and sends.
