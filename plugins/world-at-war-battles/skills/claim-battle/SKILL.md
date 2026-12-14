---
name: claim-battle
description: Find a battle, sea battle or siege on World at War's battle list and claim it, so that its own minute-by-minute site (waw-battle-<id>) can be built. Use when someone wants to pick, find or claim a battle for World at War.
---

# Claim a battle

World at War (https://matsakelarsson.github.io/world-at-war/) tells the world's wars step by step. Every battle, sea battle and siege its map marks can also get a site of its own, told minute by minute, like https://matsakelarsson.github.io/waw-battle-lutzen-1632/. Each lives in a repository `matsakelarsson/waw-battle-<id>`, which the project's owner creates when a claim is accepted. The person you are helping submits the claim; you find the battle and prepare the claim with them.

## 1. Find the battle

Fetch the battle list:

```sh
curl -s https://matsakelarsson.github.io/world-at-war/data/battle-list.json
```

It is an array of `{ id, name, kind, date, war, step, lonlat, status }`: `kind` is battle, naval or siege, `war` and `step` the war step it is marked in (counted from 1), and `status` is `open`, `building` (claimed) or `live`. Search it with a short `node -e` filter on the person's battle: its name, its place under other spellings, and its year. Names on the list are the map's, often without "Battle of".

Done when the person agrees which entry is theirs, or the search has tried each spelling and year they can think of and found none.

- **live**: the site exists, at `https://matsakelarsson.github.io/waw-battle-<id>/`. Corrections go to that repository's issues.
- **building**: someone has it. `gh search issues --repo matsakelarsson/world-at-war "<id>" --label battle-claim` finds the claim; the person can offer help there.
- **open**: go on.
- **Not on the list**: the map does not mark it yet. The person proposes it in https://github.com/matsakelarsson/world-at-war/discussions, naming the war and a source, and claims it once it is marked.

Show the person the step it opens from, `https://matsakelarsson.github.io/world-at-war/#/war/<war>/<step>`, so they see the war around it.

## 2. Prepare what the claim asks

The claim form has four fields: the battle id, the link to the map (the step above), **what you know about it** (what the sources say of the ground, the armies, and where they were and when; a few lines), and **main sources**.

Sources are the heart of a battle site: every position and time on it must come from one a reader can check. Ask the person what they have read and can get hold of: books with page numbers, studies, period maps, archaeology. Add sources you find only after checking each one exists: author, title and year match a library catalogue or the publisher, or the URL opens and says what you claim. Done when the claim names at least two checked sources and the person can get hold of each.

## 3. Hand the person the form

Build the claim form's address with every field filled in, so they only review it:

```js
const url = new URL('https://github.com/matsakelarsson/world-at-war/issues/new');
for (const [k, v] of Object.entries({ template: 'claim-battle.yml', title: `Claim: ${name}`, battle: id, where: mapLink, plan, sources })) url.searchParams.set(k, v);
```

Keep the address under 6,000 characters (shorten `plan` if it is longer), and open it in their browser (`open` on macOS, `xdg-open` on Linux, `start` on Windows), or give it to them. They read it, tick the two boxes (own words, and the licence: GPL v3 with World at War's attribution terms) and click **Create**. The form is the way in: it labels the issue as a claim, which the owner's tools read, so it is the person who sends it.

## 4. What happens next

When the owner accepts the claim, the repository `matsakelarsson/waw-battle-<id>` is created, the person gets an email inviting them to it, and the claim issue is answered with the next steps. Building the battle is the **build-battle** skill.
