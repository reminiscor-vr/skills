# The working loop

The steps of a film, in order. The program reads this table: `project status` prints the project's next step (`next: …`), and the Canvas shows it in its header (until the first render) and each shot's step in the shot's frame (until it has an output). Hints never block anything.

The first row whose **when** holds is the next step. **when** names checks from the program's fixed list, joined by `and`: `no_script`, `no_facts`, `no_subjects`, `no_shots`, `shot.no_storyboard`, `shot.no_takes`, `shot.no_output`, `timeline_empty`, `no_render`. A `shot.` check holds per shot (a later step done counts the earlier ones done: a shot with takes needs no storyboard): the shot's step is the first such row it holds, and the project's is the step of the first shot (in story order) that has one. A new kind of check needs the program changed; new rows, their order and their words only this file.

| step | when | hint | Claude |
|---|---|---|---|
| script | no_script and no_shots | Next: tell Claude the story — it writes the script | Ask for the story and the creator's files; write the script ([`SCRIPT.md`](SCRIPT.md) § 2). |
| facts | no_facts and no_shots | Next: fixed facts (who, where, the look) — ask Claude | Write the fixed facts from the script ([`SCRIPT.md`](SCRIPT.md) § 3). |
| subjects | no_subjects and no_shots | Next: subjects — give Claude photos of the characters, or skip | Make the subjects with their references; offer sheets and plates ([`SCRIPT.md`](SCRIPT.md) § 5–6). No photos: say a sheet can come from the description, or go on to shots. |
| shots | no_shots | Next: split the script into shots — ask Claude | Split the script into shots ([`SHOTS.md`](SHOTS.md) § 1). |
| storyboard | shot.no_storyboard | Next: the storyboard — ask Claude | Storyboard the shot ([`SHOTS.md`](SHOTS.md) § 2–3). |
| takes | shot.no_takes | Next: takes from the storyboard — ask Claude | Price the shot's takes and show the Run card ([`SHOTS.md`](SHOTS.md) § 4). |
| output | shot.no_output | Next: pick the output — tell Claude which take | Ask which take (or which part of it) is the shot's output ([`SHOTS.md`](SHOTS.md) § 5). |
| timeline | timeline_empty | Next: assemble the timeline — ask Claude | Put the shots' outputs on the timeline ([`RENDER.md`](RENDER.md) § 1). |
| render | no_render | Next: render a preview — ask Claude | Render a preview, then the final when the creator says ([`RENDER.md`](RENDER.md) § 1). |

## Claude and the loop

- At the end of a step, name the next one **once**, in one line, from `next` in `project status` ("Next: the storyboard of shot 2 — say when."). Don't name the same step again until something changed.
- Asked "what next?": read this file and `project status`, and answer.
- The creator says to stop: `project loop <p> off`. Then you name no next steps and the Canvas hints go; a direct question is still answered. `project loop <p> on` brings them back.
- The creator may work in any order: a step they skip is no error, and you never push them back to it.
