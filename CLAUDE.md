# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this folder is

Not a codebase. It is a personal knowledge folder for helping the user play Path of Exile 2: build review, gear upgrades, crafting, progression. There is nothing to build, lint, or test.

## Game version

The character is on PoE2 1.0.0c, league "Conquerors of Wraeclast" (see `character.md`). This is likely newer than your training data. Before giving patch-sensitive advice (skill numbers, support gem behavior, item mods, league mechanics, prices), check a current source instead of answering from memory.

- PoE2 database: https://poe2db.tw/us/
- `poedb.tw` is the Path of Exile 1 database. Do not use it for this folder.

## character.md

A static snapshot of the user's character taken from Path of Building (PoE2). It goes stale as soon as the character levels or changes gear, so check its snapshot time before relying on it, and ask whether it is still current.

- Its "Sumber data" section names the PoB build file and API response it was generated from. Refresh the snapshot from those rather than from the user's description.
- Its "Catatan" section lists the PoB config the numbers were calculated with (enemy level, resistance penalty, which conditional buffs and charges are off) and known oddities. Read it before judging defenses or comparing numbers. If the enemy level there is far below the character's current area level, the defensive numbers are too optimistic; if it is the PoB default of 82, they are too pessimistic.

## shadowonehit.md and upgrade.md

The user's end-game target (decided 2027-01-01) is the same build as the character Shadowonehit.

- `shadowonehit.md` is the reference for that build: gear, skills, passive tree, how it works, prices. Read it before giving any build, gear, skill, or passive advice, and say so when a suggestion is not part of that build.
- `upgrade.md` is the staged roadmap from the current character to that build. Follow its order: some parts of the target build make the character weaker until the supporting gear is in place.

## memory/ and pob/

When working on a PC without the user's auto-memory for this folder, read `memory/MEMORY.md` and the notes it links to at the start of a session: they are a copy of that memory as of 2026-12-27. The matching PoB build is `pob/act5-version1.xml`.

## Rules

- Use only data the user exported themselves (PoB, screenshots, stash notes). Never suggest or use tools that read game memory or automate input; they violate the game's terms of service.
- Write file contents in Indonesian, keeping game terms (skill, item, mod names) in English, as `character.md` does.
- When the user asks you to search the trade site for an item, search Instant Buyout listings only (trade status `securable`, "Instant Buyout"). Do not offer whisper (In Person) listings unless the user asks for them.
- When recommending or listing trade items, give every item its own hyperlink, on the item name, that opens that exact listing. This includes each alternative and every row of a comparison table. Never give only the name and stats, or one link to a broad search, because the user then has to match the item by hand.
  - There is no direct URL for a single listing, so build one search per item: POST to `/api/trade2/search/poe2/<league>` with base type, item level, quality, and exact values (`min` = `max`) for the mods, plus the item name in `term` for Rare items. Add filters until `total` is 1, then link to `https://www.pathofexile.com/trade2/search/poe2/<league>/<id>`. Leave the price out of the filters, so the link still works after a price change.
  - A name alone is not enough ("Rift Jack" on Dastard Armour matched 63 listings on 2027-01-01). If `total` cannot be brought down to 1, say which result in the list is meant. Space the requests out, because the site rate-limits searches.
  - An empty result means the item was sold or delisted; tell the user this when giving the links.
- In this folder, skip the full change plan from the global rules (Goal, Files to change, Risks, and so on). Before editing a file, just state in one or two sentences what will change and in which file, then wait for the user's confirmation. If the user already said to do it right away, no confirmation is needed.
