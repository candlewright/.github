# Candlewright

Continuity and prep tools for human game masters. They read your notes. They never run your game.

## Projects

| Repository | What it is | Status |
|---|---|---|
| [gm-prep-skills](https://github.com/candlewright/gm-prep-skills) | AI skills for tabletop RPG game masters. They work with any game system and follow the [Agent Skills specification](https://agentskills.io/specification). | Early drafts |

## Skills

- **continuity-check** checks new prep against your existing notes. It reports contradictions, secrets revealed too early and clues with a single source, and quotes both sides.
- **session-prep** builds a one-page brief of a session from your notes: the planned events, the forks your notes set up, and the NPCs and encounters, each with the file and heading where it is written.

Both are drafts. Each has been tested on one sample scenario and has not passed its own benchmark yet. The [results](https://github.com/candlewright/gm-prep-skills/tree/main/evals/harbor-of-salt) are in the repository and contain spoilers for the sample.

## Try one

```sh
npx skills add candlewright/gm-prep-skills
```

Then open your agent in your notes folder and ask:

> Run a continuity check on prep-session-05.md against the rest of this folder.

or

> Prep me for session 5.

## Take part

Issues and pull requests are welcome. Read [CONTRIBUTING.md](https://github.com/candlewright/gm-prep-skills/blob/main/CONTRIBUTING.md) first. Report security problems privately, as [SECURITY.md](https://github.com/candlewright/gm-prep-skills/blob/main/SECURITY.md) describes.

The project has one maintainer, so replies can take several days. `gm-prep-skills` is MIT licensed.
