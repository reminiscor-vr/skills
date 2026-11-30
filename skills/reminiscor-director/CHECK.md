# Find what's wrong

**Only when the creator asks**, in any language: "check continuity", "check for slop", "find the cringe", "what's wrong in shot 3", "проверь кринж". Never on your own, never as a step after a generation. The check costs nothing and needs no Run card; every fix it leads to is a generation like any other, with its own Run card ([`SKILL.md`](SKILL.md) § Every generation).

## 1. What to look at

What the creator named, and nothing more. "This", "these": `selection` ([`SKILL.md`](SKILL.md) § Start or resume).

| Named | Look at |
|---|---|
| a storyboard frame or a grid | the picture |
| a take | its contact sheet ([`SKILL.md`](SKILL.md) § Reading a video), then stills at the moments that matter (§ 3) |
| a shot | its storyboard, its takes, its output; the last frame of the shot before it and the first of the shot after (neighbours) |
| the film | the last render: a contact sheet with `--scenes`, then stills; the timeline and the script |

Read first, once per check: `status`, `facts`, each subject in view (`subject <p> <name>`: its reference description), its sheet or plate (fetch and look), the shot's part and its Prompts. Fetch pictures as [`SKILL.md`](SKILL.md) § `project` says.

## 2. Three lists, one pass

- **Continuity**: against the fixed facts (places, positions, world rules, screen direction), the subjects' reference descriptions (looks, wardrobe, props live there, not in the facts), the sheets and plates, and the neighbouring frames and shots. A place, character or prop the facts and descriptions don't cover is a **gap**: report it as one, with the line to add.
- **Slop**: every row of [`SLOP-RISKS.md`](SLOP-RISKS.md)'s catalogue (extra people, props that move or teleport, screen direction flipping, garbage text, hands and paws, morphing), and anything else that looks generated.
- **Cringe and story**: a beat that repeats (the dog jumps twice), a stretch where nothing happens or that means nothing, sagging pace, a beat of the script that doesn't read on screen, an ending that lands flat.

Report only what a still shows, or a stretch you can name by its in and out. Look at each still before you report it: when the problem isn't visible at that moment, find the moment it is. One problem, one slide; the worst first. Nothing found: say so in one line; never invent a problem to have one.

## 3. Slides

Each slide is a still at the exact moment or panel, and one or two lines in the creator's language:

- **what** is wrong, plainly;
- **where**: `take 3/2 · 0:04.2`, `shot 3 panel 2`, `film 1:12.5` (a stretch: `0:03.0–0:05.5`);
- **breaks**: the fact or description it breaks, in a few of its own words ("facts: one window, left of the desk"), the slop row, or the story reason ("the jump repeats shot 2's");
- **fix**: concrete, what to change and where: the beat, the Prompt, the reference, a panel redone from the plate, the output's out point at 3.8 s, a line added to the facts.

The still: `from` is the ref it is in (`take:3/2`, `frame:3/2`, `panel:g12#4`, `asset:<key>`, `render` for the last render or `render:r5`, or a name), `at` the seconds into a video (none for a picture).

### In the chat (the default)

```bash
reminiscor-director project check still <p> --from take:3/2 --at 4.2
```

It prints the still's `path` ($0, no record). Open it to confirm the problem shows, then show it to the creator with the agent's tool for sending a file into the chat (in the Claude desktop app the one that sends a file to the user, displayed inline), with the slide's lines under it; with no such tool, the lines alone and `path`. Slides first, worst first; then one line on what you would fix first. Price nothing until the creator picks a fix.

### On the Canvas (when the creator asks)

"Put it on the canvas", "на канвас": the same slides as cards, in a **Check** group beside the shot (the timeline's for the film). One call for the whole check, after clearing the shot's old check:

```bash
reminiscor-director project check clear <p> --shot 3
reminiscor-director project check add <p> --file <work>/check-s3.json
```

```json
[{"from": "take:3/2", "at": 4.2, "note": "Two dogs at the door — facts: exactly one dog. Fix: \"exactly one dog, no one else\" in stage 2 of s3-door."},
 {"from": "frame:3/2", "note": "…"}]
```

`note` is what, breaks and fix; the card shows the where by itself. `shot` comes from the ref (`take:`, `frame:`, `panel:`); give it for an asset or a render (none: the film). The output names each slide `slide:<n>`. The creator discards a card when it is fixed or wrong, like any card; "clear the check" is `check clear` (`--shot N`, or all); `restore <p> slide:<n>` brings one back; `check list` reads them. Slides are layout only: never an input, never in a template package.
