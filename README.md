# Session Toolkit

Session Toolkit is a marketplace for project-independent plugins for Codex and Claude Code. Its first plugin, `session`, provides an on-demand summary of the current conversation. It reports local changes, next steps, decisions that need your input, and pull or merge requests. It also works in sessions without a ticket or Git repository.

## Codex

Run these commands in a terminal:

```sh
codex plugin marketplace add https://github.com/safloresg/session-toolkit.git
codex plugin add session@session-toolkit
```

Open a fresh Codex session and enter `$session:summary`.

## Claude Code

Run these commands in a terminal:

```sh
claude plugin marketplace add https://github.com/safloresg/session-toolkit.git
claude plugin install session@session-toolkit
```

Open a fresh Claude Code session and enter `/session:summary`.

The summary uses the current conversation and available workspace evidence. You can invoke it again after a decision, a review, or a change of scope. Each host installs the plugin separately.

## Review in Emacs

If your terminal opens file links in a sidebar and you prefer Emacs, ask for local paths as plain text. After the summary, say “open this worktree in Magit” to launch Emacs on the desktop. This workflow does not require a URL handler.

## License

[MIT](LICENSE)
