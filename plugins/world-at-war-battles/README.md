# World at War plugin for Claude Code

Helps you add a battle to [World at War](https://matsakelarsson.github.io/world-at-war/),
an interactive map of the world's wars. Every battle, sea battle and siege the
map marks can get a site of its own, told minute by minute, like
[the Battle of Lützen](https://matsakelarsson.github.io/waw-battle-lutzen-1632/).
With this plugin, Claude Code helps you:

- **find and claim a battle** (`claim-battle`): look it up on the battle list,
  check that nobody has it, gather your sources, and fill in the claim form
  for you to send;
- **build it** (`build-battle`): once the claim is accepted and you have the
  battle's repository, research it into notes, draw the ground, the forces and
  the moments in the project's style, check it, and open pull requests.

## What you need

- [Claude Code](https://claude.com/claude-code)
- a GitHub account, and the [GitHub CLI](https://cli.github.com/) signed in
  (`gh auth login`)
- [Node.js](https://nodejs.org/) 22 or newer, and git

## Install

In Claude Code:

```
/plugin marketplace add matsakelarsson/waw-claude-plugin
/plugin install world-at-war-battles@world-at-war
```

Then ask, for example, "I'd like to build the Battle of Fehrbellin for World
at War".

## How a battle gets made

1. You claim a battle with World at War's
   [claim form](https://github.com/matsakelarsson/world-at-war/issues/new?template=claim-battle.yml)
   (the plugin fills it in).
2. When the claim is accepted, the battle gets its repository,
   `matsakelarsson/waw-battle-<id>`, and you are invited to it with write access.
3. You build it on branches and open pull requests; each is built, checked and
   reviewed before it goes live.
4. When it is done, it gets a "Watch the battle" button on its war step.

The rules for format, research and style live in the battle repository
(`README.md`, `BATTLES.md`) and in World at War's
[CONTENT_GUIDE.md](https://github.com/matsakelarsson/world-at-war/blob/main/CONTENT_GUIDE.md);
the plugin points Claude at them rather than repeating them.

## Licence

GNU GPL v3.0 or later (`LICENSE`), with the attribution terms in `NOTICE.md`.
