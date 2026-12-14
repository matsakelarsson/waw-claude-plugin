---
name: build-battle
description: Build or change a World at War battle site (a waw-battle-<id> repository) in the project's style: research, battle.yaml, terrain, checks and pull requests. Use when working in a waw-battle-* repository, or once a battle claim has been accepted.
---

# Build a battle

A battle site tells one battle at the scale of the field, minute by minute: the ground as it was, every unit drawn to scale where it stood at each moment, and moments written from the sources. The repository `matsakelarsson/waw-battle-<id>` was made from `waw-battle-template` when the claim was accepted, with the battle's id, name, war and step already in `battle.yaml`; the rest of that file is the template's made-up sample, to be replaced.

## 1. Get the repository

```sh
gh api user/repository_invitations --jq '.[] | "\(.id) \(.repository.full_name)"'
gh api -X PATCH user/repository_invitations/<id>      # accept it
gh repo clone matsakelarsson/waw-battle-<id> && cd waw-battle-<id>
npm ci && npm test
git switch -c ground
```

Done when the clone's `npm test` passes and you are on a branch. `main` takes changes by pull request only.

## 2. Read the project's rules

These are the single source of truth for format, process and style; where this skill and they differ, they win. Read each before writing anything:

- `README.md`: the format of `battle.yaml`, **Terrain**, and **Working on it**.
- `BATTLES.md`: **Decisions**, **Making a battle** (a claimed battle starts at its step 2), **Checking the tracks**, **Checking a battle in a browser**, **Research** and **Gotchas**.
- World at War's `CONTENT_GUIDE.md` for tone and sourcing: `curl -s https://raw.githubusercontent.com/matsakelarsson/world-at-war/main/CONTENT_GUIDE.md`.
- A finished battle, as the bar to meet: `gh repo clone matsakelarsson/waw-battle-lutzen-1632` (its `battle.yaml`, `research/` and README) and its site, https://matsakelarsson.github.io/waw-battle-lutzen-1632/.

Done when each section named above has been read.

## 3. Research into notes

The person you are helping is the historian: their sources and judgement lead. Keep what you measure, fetch and read in `research/`, as BATTLES.md's **Research** says: notes per source, the scripts that place things, downloads left out of git. Each position, time, strength and name traces to a note, and the note to a source with its page. Where sources disagree, the text says so and names them.

## 4. Build in order, one pull request per stage

Each stage is a branch and a pull request, so the owner reviews the battle as it grows:

1. **Ground**: `view`, `sides`, `start` and `end`; `terrain.relief` and `terrain.ground`, then `node tools/terrain.mjs`; period features and towns, each with its source.
2. **Forces**: units and people, with their tracks.
3. **Moments**: written from the notes with them open; after each moment's `t:`, a comment names the notes it comes from.
4. **README**: the battle's own sections (sources, the ground, where the map differs from the sources), like Lützen's.

Before each pull request, every check passes with no warnings: `npm test`, `npm run build`, `npm run tracks`. Then look at it through `node tools/probe.mjs` (BATTLES.md, **Checking a battle in a browser**) at desktop and phone widths, in light and dark, at the moments the stage touches, and read the screenshots. Push the branch and open the pull request; its template asks for the sources used. The pull request's **build** check must pass; the owner merges it.

## Shared files

`site/`, `tools/`, `tests/`, the workflow and the package files come from `waw-battle-template` and are kept in step by the owner; a pull request that changes them fails its **build** check. A change to how every battle is drawn or checked is a pull request to https://github.com/matsakelarsson/waw-battle-template, made there.

## Done

When the battle is complete, say so in the claim issue in `matsakelarsson/world-at-war`. The owner then puts it on the map, behind a "Watch the battle" button on its war step.

Contributions are licensed under the GNU GPL v3.0 or later with the attribution terms in `NOTICE.md`; text is written in the contributor's own words.
