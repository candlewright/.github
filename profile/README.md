# Candlewright

Continuity and prep tools for human game masters. They read your notes. They never run your game.

| Repository | For | Skills |
|---|---|---|
| [gm-prep-skills](https://github.com/candlewright/gm-prep-skills) | Any game system | 9 |
| [gm-prep-skills-dnd5e](https://github.com/candlewright/gm-prep-skills-dnd5e) | D&D 5e, with the 2014 or the 2024 rules | 5 |

All of them are open AI skills that follow the [Agent Skills specification](https://agentskills.io/specification).

## Skills for any game

**Before a session**

- **session-prep** builds a one-page brief of the session from your notes.
- **continuity-check** finds contradictions in new prep, secrets revealed too early and clues with a single source.
- **faction-moves** offers three things that a faction might do next, based only on what it could know.

**After a session**

- **session-wrapup** turns your notes or a transcript into a log entry.
- **player-recap** writes a recap for your players, without the secrets.
- **thread-audit** lists what your session log left open, and where each thread began.

**New material, always as a proposal**

- **npc-maker** creates an NPC who fits your notes, and lists every fact that it adds.
- **handout-writer** writes a letter, notice or other document, with only what its author could know.
- **rumor-mill** turns your notes into six rumors, and tells you which are true.

## Skills for D&D 5e

- **encounter-builder** builds a fight that fits your notes. A script works out its difficulty.
- **stat-block-picker** finds existing stat blocks for a creature or person in your notes.
- **trap-and-hazard-maker** makes a trap or natural hazard, with a sign to notice and a way past it that needs no roll.
- **escape-scene** writes a scene in which the party runs from something that it can't beat.
- **scene-stress-test** names the spells and class features of your party that would end or skip a prepared scene.

## Try them

In Claude, choose **Plugins > Add > Add marketplace** and enter `candlewright/gm-prep-skills` or `candlewright/gm-prep-skills-dnd5e`.

In Codex, Cursor, Gemini CLI and other agents:

```sh
npx skills add candlewright/gm-prep-skills
npx skills add candlewright/gm-prep-skills-dnd5e
```

Each repository also has a ZIP file of every skill, and [install steps for other apps](https://github.com/candlewright/gm-prep-skills#install). Then open your agent in your notes folder and ask:

> Run a continuity check on prep-session-05.md against the rest of this folder.

or, with the D&D skills:

> Build a fight at the toll gate for four level 2 characters. 2014 rules.

## How well do they work?

**All 14 are early drafts.** We test each one on sample campaigns, with a checklist written before the first run, and publish the results, good or bad. They work clearly better on Claude Sonnet than on Claude Haiku, and nobody has tested them in Gemini or ChatGPT yet. Check what they give you.

The results are in [gm-prep-skills](https://github.com/candlewright/gm-prep-skills/tree/main/evals) and [gm-prep-skills-dnd5e](https://github.com/candlewright/gm-prep-skills-dnd5e/tree/main/evals). They contain spoilers for the samples.

## Take part

Did a skill get your notes wrong? Open an issue in [gm-prep-skills](https://github.com/candlewright/gm-prep-skills/issues/new/choose) or [gm-prep-skills-dnd5e](https://github.com/candlewright/gm-prep-skills-dnd5e/issues/new/choose), without private notes. Pull requests are welcome too: read the CONTRIBUTING.md of the repository first. Report security problems privately, as its SECURITY.md describes.

The project has one maintainer, so replies can take several days.

Our own work is MIT licensed. Rules material and one sample campaign are under Creative Commons licenses, as each repository says. Candlewright is not affiliated with or endorsed by Wizards of the Coast.
