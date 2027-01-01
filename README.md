# furststack

The agent skills I use, kept in one place. They work in Claude Code and Codex.
Inspired by [tstack](https://github.com/t3dotgg/tstack).

## Skills

| Skill                 | Say         | What it does                                                                                                           |
| --------------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------- |
| `council`             | "council"   | Has strong models from different providers judge what you ask and can fix it, or has each make a version and vote.     |
| `leaving-pr-comments` | (automatic) | Marks every comment an agent posts on your behalf as AI-written, and keeps it in plain prose.                          |
| `purpose`             | "purpose"   | Writes a short page on what a project is for and what matters most, for agents to judge ideas and designs by.          |
| `research`            | "research"  | Researches an idea for your app, or uses the app to find some, and reports what is worth building, if anything.        |
| `ship`                | "ship it"   | For projects without PRs: reviews the branch in a fresh subagent, fixes the findings, merges and deploys.              |

## Install

```bash
git clone https://github.com/furst/furststack
cp -R furststack/skills/* ~/.claude/skills/   # Claude Code
cp -R furststack/skills/* ~/.codex/skills/    # Codex
```

To keep a single copy, symlink each skill instead of copying it:

```bash
ln -s "$PWD/furststack/skills/leaving-pr-comments" ~/.claude/skills/leaving-pr-comments
```

## Requirements

- An authenticated [GitHub CLI](https://cli.github.com) (`gh`), for
  `leaving-pr-comments`.
- Models from at least two providers, for `council`. T3 Code reaches them
  directly; elsewhere the other providers' CLIs need to be installed.

## Make them yours

`leaving-pr-comments` names me (Andreas, @furst) in its attribution line.
Swap in your own name and GitHub login before you use it.

## License

[MIT](LICENSE)
