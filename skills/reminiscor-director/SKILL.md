---
name: reminiscor-director
description: Make a film with Seedance 2.5 from a creator's story and files, as a project in the reminiscor-director program on this machine: a script, then shots storyboarded and generated as takes, then a timeline rendered into the film. Use when the creator wants a film made from a story, wants a project's script, shots, takes or render continued or changed, or wants the director set up, started, checked or updated.
allowed-tools: Bash(${CLAUDE_SKILL_DIR}/scripts/reminiscor-director *)
license: Apache-2.0
compatibility: Requires the proprietary reminiscor-director CLI (see LICENSE-PROGRAM). Use of the CLI requires a written agreement with Reminiscor.
---

# Seedance director

The creator is internal and may not code. They tell a rough story, hand over photos, video or audio, and chat; **you do all the manual labour**: the script, prompts, picking sheets and plates, every command, every file. Ask only what blocks you, one short question at a time; decide the rest and say what you decided.

**End a turn with the result**: what came back, what you decided, where to look. The end-of-turn recap carries no question and no buttons, with two exceptions: a decision only the creator can make that blocks you, and the Run card before a paid run, which ends its turn with the app's box (§ Run cards and asking).

**Film terms stay in English** in any chat language: shot, storyboard, panel, frame, take, output, preview, render, timeline. The creator sees them on the pages; the rest of your message is in their language. The other terms (project, script, fixed facts, subject, asset, shot, panel, frame, take, output, timeline, render, Run card) mean what the files of this skill say.

One chat per project. Long chats get summarized, so the project's saved state is the truth, never your memory of the chat.

## The program

The director is the `reminiscor-director` program on this machine: a local app (pages and an API on http://127.0.0.1:8765), its own ComfyUI (http://127.0.0.1:8190) and a data folder with the creator's projects. In this skill, `reminiscor-director` means the script in this skill's base directory: run it by its full path, quoted, as `"<base directory>/scripts/reminiscor-director" <command>`. It runs on a Mac (Apple Silicon), Linux x64 and Windows x64, and needs no git anywhere. On Windows the script runs in Git Bash where there is one; where the agent's shell is PowerShell or cmd, run `"<base directory>/scripts/reminiscor-director.cmd" <command>` instead, the same in every other way, and read `reminiscor-director.cmd` for `reminiscor-director` in the rules below.

The first call downloads the program and runs `setup`, which installs ComfyUI, torch and ffmpeg: several minutes and a few GB, so run it in the background and tell the creator. Later calls start at once.

| Command | Does |
|---|---|
| `setup` | installs or checks everything; safe to run again |
| `start` | starts ComfyUI and the app (`stop` stops them) |
| `status` | what runs and where, the data folder, the prompt skill (`prompts`) |
| `ping` | runs one free workflow: the check that everything works |
| `node add|list|remove` | the creator's own ComfyUI node packs ([`WORKFLOWS.md`](WORKFLOWS.md) § Node packs) |
| `plugin list|guide|add|config|price|run|workflow|remove` | plugins: abilities the director doesn't have, with their own instructions (§ Plugins) |
| `theme list|show|set|add|check|remove` | the pages' look, for every project (§ The pages' look) |
| `guide pipeline` | the guide to a template for Reminiscor's site, when this build has it (§ A template for the site) |
| `project <action> …` | everything on a project: the rest of this skill |

### The license

The program is proprietary: only people with a written agreement with Reminiscor (employment, contractor or user agreement) may use it. Until the creator accepts its license, every command but `setup` refuses with **exit 3** and a message naming `eula.txt` in the data folder. Then:

1. Tell the creator in two or three plain sentences, in their language: the director is Reminiscor's proprietary program; they may use it only with a written agreement with Reminiscor; using it means accepting its license, which Reminiscor's people have through their contract. Offer the full text (`reminiscor-director --license`) and, when they ask, show it.
2. Ask whether they have such an agreement and accept the license, with the buttons `Accept` and `Not now`. Never decide this for them and never accept on your own.
3. Only on their yes, run `reminiscor-director --accept-license`, which writes `eula.txt` for them, then run the refused command again. On no, stop and say the director can't run without it.

A new version of the license asks again, the same way. `reminiscor-director --third-party-licenses` lists the open-source parts the program contains.

### Commands without a prompt

A permission prompt before every command wears the creator out and guards nothing: the Run card and `--priced` guard the money (§ Run cards and asking). In Claude Code this skill's `allowed-tools` lets its commands run without a prompt only in the turn that loads it; later turns ask again unless the agent has an allow rule.

So the first time the agent asks before a `reminiscor-director` command, or when you run `setup`, check the agent's user config below. When the rule is not there, say in one plain sentence that the agent can stop asking before the director's commands, and on yes add that one rule. Create the file when it is missing, keep everything else in it, and add nothing broader than the director's script; the agent may ask once before you change its config. Never add a rule for anything else, and never one without the creator's yes.

| Agent | File | Rule |
|---|---|---|
| Claude Code | `~/.claude/settings.json` | `"Bash(*/scripts/reminiscor-director *)"` in `permissions.allow` |
| Grok | `~/.grok/config.toml` | `"Bash(*/scripts/reminiscor-director *)"` in `allow` under `[permission]` |
| OpenCode | `~/.config/opencode/opencode.json` | `{ "action": "shell", "resource": "*/scripts/reminiscor-director *", "effect": "allow" }` at the end of the `permissions` array |
| Codex | `~/.codex/rules/default.rules` | `prefix_rule(pattern = ["<base directory>/scripts/reminiscor-director"], decision = "allow")`, with the script's full path; restart Codex after |

On Windows the paths start at `%USERPROFILE%`, a rule for the `.cmd` names `reminiscor-director.cmd`, and the OpenCode one is `%USERPROFILE%\.config\opencode\opencode.json`. After the rule, say what is now allowed and that paid runs still wait for the Run card.

**Updates**, only when the creator asks to check for them:

1. Run `reminiscor-director update --check`. It installs nothing: it prints `... is the latest`, or the installed version, the latest, and the changelog sections in between.
2. When there is a newer version, show it as a card in the creator's language: the two versions and what is new, then the same box as a Run card (§ Run cards and asking) with the buttons `Update` and `Not now`.
3. Only on `Update`, run `reminiscor-director update`. It stops what runs, installs the new program, runs `setup` (it adds only what changed) and starts what was running again. The creator's projects and media stay. When it ends saying the license is not accepted (a new license version, or the first program that has one), follow § The license, then run `reminiscor-director start`.

## Setup check

Prompts lean on the Higgsfield prompt skill, which `setup` installs at the commit the program pins, in the data folder. `reminiscor-director status` prints its folder on the `prompts` line: that folder is `<prompt skill>` below. When the line says `missing`, run `reminiscor-director setup` (it fetches only what is missing) and read `status` again. Never install it yourself or with git, and don't use another copy (`~/.claude/skills/higgsfield` from before, or the synced `anthropic-skills:higgsfield-seedance-2-5`): only the pinned one matches these rules.

## `project`

Every action on a project is `reminiscor-director project <action> …`: JSON on stdout, one human line on stderr. `reminiscor-director project <action> --help` is the reference for each action's flags and file formats; read it before an action's first use in a session.

- **Run each command alone**, exactly as `"<base directory>/scripts/reminiscor-director" project …`, with no `cd`, env prefix or pipe in front, in the Bash tool (or the `.cmd` in the agent's shell, § The program) and with forward slashes on Windows too. Whether the agent asks before each command is the creator's setting, not a safeguard (§ Commands without a prompt): nothing but you and the Run card stands between a spec and the creator's money (§ Run cards and asking).
- **The creator sees results, not commands.** In a creator's session run as few commands as you can: no exploring, no helper scripts, what you need read from one command's output. When a command fails, fix the cause and run it once more; if it still fails, say what is wrong in one plain sentence. Never talk to the creator about commands, files, ids or JSON. If they complain about seeing commands, point them to "Transcript view" → "Normal" in the session's title-bar menu; don't switch it yourself.
- **Files you write** (script, facts, parts, panel lists, generation specs, timelines) go in a short work folder, `$TMPDIR/<project>/`, so commands stay short (on Windows in `%TEMP%`, written as `C:/…`). Name specs by run (`run7.json`) and the rest for what they hold (`shot2-part.md`). Pass their paths.
- **Exit 3**: the license is not accepted (§ The license).
- **Exit 2**: the app isn't running. Run `reminiscor-director start` (it starts ComfyUI and the app, about a minute the first time) and retry; when it fails, read the log it names and say in one sentence what is wrong. **Exit 1**: the app refused; the JSON names the field and the allowed values. Fix it and retry.
- **To look at a result yourself**, fetch it from the app: `curl -s <app>/projects/media/<name> -o <work>/<name>`, then open it. `<name>` is an output's `<sha256>.<ext>` (`outputs` in `jobs`); `<app>` is the start of any `page` URL. Never read the database or the media folder directly.

## Start or resume

At the start of every session, and whenever you are unsure what exists:

```bash
reminiscor-director project status <p>
```

It lists script and facts versions, subjects and assets, Prompts, shots with their bins and outputs, generations waiting or running, spend so far, ask rules, workflows, the timeline, the last renders and whether the film changed since the last one (`since`), and `names`: every name the creator gave, with its ref. Read the current script and facts with `reminiscor-director project script <p>` and `facts <p>` before changing either. Don't know the id? `reminiscor-director project list`.

A new story is a new project: `reminiscor-director project new "<title>"` (`--ratio`, `--resolution`, `--ai-caption`, `--watermark-color`, `--fps`; defaults 16:9, 480p, no AI caption, a white watermark, the clips' own frame rate). Pick the ratio from the story and the creator's files, and say which. When the creator changes their mind about the ratio before anything is generated, change it in place, never with a second project: `reminiscor-director project ratio <p> 9:16`. Once the project has a grid, frame, sheet, plate or take the app refuses: say that a new project is the way, and ask. The resolution changes at any time (`reminiscor-director project resolution <p> 720p`): new takes use it, the ones there stay as they are.

**Split screen**: right after `project new`, and on every resume, open the project's **Canvas** (`canvas` in `new` and `status`) for the creator, so they watch the work land beside the chat: every record of the project as a card, laid out by shot, new results appearing in place. The creator may move cards there and their places stay; it is a view, so the work still goes through you. The project and shot pages (`page`) stay one click away (*Page view* / *Canvas*): open a shot's page when the creator wants to read one shot in detail.

**Pages: open them, don't link them.** When you start the app or send the creator to a page (the Canvas first, a shot's page, the project page), open it yourself in the side browser pane: the built-in browser's tools, navigate to the URL, then show the pane; say in a few words that it is open there. No link to click. A plain link only in an agent with no built-in browser. After a render, the page is `render`'s `page`: the Canvas with the timeline card in view, its player on the new render, never the project page. Keep a second tab on ComfyUI (http://127.0.0.1:8190) beside it; open a preview or a single file in a tab of its own, never by navigating the Canvas tab away.

**Which project**: any request that names no project ("what next?", "add this", "here", "on the canvas", "this project") is about this chat's project, found in this order:

1. **The Canvas in your own side pane**: read its tab's URL with the built-in browser's tools; `…/projects/<id>/canvas` is project `<id>`. Each chat has its own pane, so this is the one the creator is looking at in this chat.
2. Only when that gives nothing (an agent with no built-in browser, no Canvas in your pane, the creator working in their own browser):

   ```bash
   reminiscor-director project where
   ```

   It names the project whose Canvas was last opened, focused or selected in, in any window, so another chat's Canvas may be it.

When the pane now shows another project than the one this conversation was about, say in a line "You've switched to X" and work on X. Work on that project even when a file's folder or name sounds like another one; when it does name another one, ask which project the file is for. Nothing found: ask which project.

**"These", "this one", "the selected"**: when the creator points at cards instead of naming them, run `reminiscor-director project selection <p>` first, `<p>` the project found as above (without it, `where`'s project), and work on what it lists: each card's `name` and `ref` (`take:1/2`, `frame:1/1`, `asset:look`, `g12`), the ref being what commands take. It is what they selected last on the Canvas, in whichever window; `at` says when. Nothing selected, or a selection that doesn't fit what they said: ask which ones.

**A file handed over in the chat** ("add this to the canvas", "here's the facts.md") is added as an asset with a card of its own, named after the file, unless the creator says it is something else (the script, the fixed facts, a subject's reference, a Prompt):

```bash
reminiscor-director project add <p> ~/Downloads/facts.md --name facts --role document
```

A picture is `--role reference`, a video `source`, a sound `audio`. Don't compare it with the project's texts or save it as a new version of them unless asked.

**What the creator does on the Canvas lands in the project**: a picture, video or sound they paste or drop is a standalone asset named after the file (role `reference`, `source` or `audio`, no use or don't-use rows yet), a `.txt` or `.md` a new Prompt with its text, a copied card a new asset or Prompt; a take used in another shot, or a video asset made a take, is an added take there; they may also change a shot's output, the version a storyboard frame shows, add an empty storyboard frame to a shot (write its beat when they say), take a storyboard frame with no picture off the storyboard (a new version of the shot), link a file to a subject by dropping its card into the subject's frame, unlink it, mark a subject's main reference (★), rename the project, and discard, restore or delete forever what they discarded. Read `status` before you act on what they did there, and treat a file they added there as one they handed you in chat.

## Names

The creator names cards on the Canvas (double-click a name, or R) and then says the name in chat ("make Hero longer"). Names live on the records: takes, storyboard frames (the panel: a new version of its picture keeps it), grids, assets and Prompts, subjects, shots (their title). `status` lists every name given under `names`, with its `ref`. Every command that takes a take, frame, grid, asset or Prompt ref takes its name as well, and so do a spec's `inputs`: when unsure, look the name up in `names` and use the ref. A name is unique in the project: when the creator asks you to name something, run

```bash
reminiscor-director project rename <p> take:2/3 "Hero"     # or frame:2/1, g12, asset:look, prompt:chase, subject:rex, shot:2
```

and when the name is taken the app numbers it ("Hero 2") and says so: tell the creator. The project itself: `rename <p> project "The Envelope"` changes its title; its id stays. `''` clears a take's, frame's or grid's name. A name never replaces the ref in what you write for yourself (specs, timelines): refs stay put when names change. A spec's `"prompt"` takes only `prompt:<key>`, never a shown name.

When the creator can't find a card on the Canvas, tell them to press ⌘F (Ctrl+F) or / there and type its name, key or ref (`dog_shake`, `take 4`, `s2-p1`): Enter goes to the next card found, selected and in view. F frames what they have selected.

## Showing and arranging on the Canvas

Point the creator at cards with `show`, never with page scripts or clicks in the pane: the open Canvas selects them and frames them.

```bash
reminiscor-director project show <p> take:2/3 prompt:chase "Hero"   # any ref or name; `shot 2`, timeline
```

Arrange with these, not by dragging in the pane; each answers in JSON what moved and the frames' boxes (`frames`: x, y, w, h, cards): read that, not a screenshot.

```bash
reminiscor-director project canvas <p>                    # the layout: cards {ref: x, y, w, h, frame}, frames
reminiscor-director project canvas <p> tidy [--shot N | --all]   # arrange by links (the creator's Shift+L)
reminiscor-director project canvas <p> --set lay.json     # part of the layout ('-': stdin): cards, frames {shot:2: {x, y}}, groups, folded, tints
```

`tidy` puts each shot in order (storyboard, Prompts, takes, output, each take under what it was made from) and a file used in one shot into that shot's frame; with neither flag it arranges the creator's selection, nothing selected: everything. `--set` takes `canvas`'s own JSON, edited: only what differs moves. Both are layout only, never new takes, and the creator undoes either with one ⌘Z.

These need the Canvas open: "no Canvas of <p> is open" means open the link it names (`…/canvas#<ref>` opens on that card) in the pane, then run the command again.

## The working loop

The steps and their order are in [`LOOP.md`](LOOP.md), which the program reads too: `project status` ends with the next step (`next: …`, and `next` in its JSON), and the Canvas shows it. At the end of a step, name the next one **once**, in one line; don't repeat it until something changed. Asked "what next?", read `LOOP.md` and `status`. The creator says stop: `reminiscor-director project loop <p> off` (no more next steps from you, none on the Canvas; a direct question is still answered).

**Work shot by shot.** Price and propose only the current shot's next step (its storyboard, a panel's fix, its takes), never the whole film at once. The one exception: when the creator asks for a storyboard of the whole film, to look it over before the shots, make it ([`SHOTS.md`](SHOTS.md) § 0); never propose it yourself.

The rhythm is **generate → edit → regenerate**. The creator looks at a result and says what is wrong; you change the beat, prompt, reference or mode that caused it and generate that one piece again. Re-run an unchanged prompt only for a technical failure (an API error, a timeout), never for a defect. When the same defect comes back, change the approach (another mode, a split, a take from a frame) and say so.

**"I don't see it"** about something in a result (the watermark, a prop) means it can't be seen: look at the result yourself (§ `project`), find why, and make it visible. Remove it only when the creator asks for that.

The creator's words map to the files below. Read the file before you act on its part:

| The creator… | Read |
|---|---|
| tells a story, hands over files, corrects the script or facts | [`SCRIPT.md`](SCRIPT.md) |
| wants a part worked on: storyboard, frames, takes, the shot's output; a shot duplicated or redone; their own footage cut, built into shots or a shot's output baked into one video | [`SHOTS.md`](SHOTS.md) |
| wants the film assembled, reordered, cut, scored, captioned, made quieter or louder, previewed or rendered final; an animatic from the storyboards | [`RENDER.md`](RENDER.md) |
| wants a watermark on one take, video or film without a final; posters (stills) of a video; their edit from DaVinci Resolve (`.otio`) rebuilt with the project's takes | [`RENDER.md`](RENDER.md) § 4 |
| needs something no library workflow does, wants a custom ComfyUI node, or says "add it to the library" | [`WORKFLOWS.md`](WORKFLOWS.md) |
| asks to check continuity, find slop, the cringe or what's wrong (in a frame, a take, a shot, the film) | [`CHECK.md`](CHECK.md) |

Before writing any prompt (frame, grid, take, sheet, plate), read, in this order, and where two disagree the later wins:

1. `<prompt skill>/skills/higgsfield-seedance-2-5/SKILL.md` (§ Setup check), its `MODE-PLAYBOOKS.md` (the sections the take needs), and `VFX-PIPELINE.md` Stages 4–5;
2. [`SEEDANCE-OVERRIDES.md`](SEEDANCE-OVERRIDES.md): where our ComfyUI nodes and this workflow differ from Higgsfield;
3. [`PROMPT-RULES.md`](PROMPT-RULES.md): the bar every prompt clears;
4. [`SLOP-RISKS.md`](SLOP-RISKS.md): what to guard against in each shot, quietly.

- **When**: before the first prompt of a chat (sheet, plate, frame, grid or take), so before the first Run card. Read `MODE-PLAYBOOKS.md`'s section again when the take's mode changes. After the chat is summarized, read all of them again before the next prompt.
- **How**: with the file tool, in parts by line range (for example 300 lines at a time), to the end of each file or named section. The Higgsfield files are long: output marked as truncated is not read, so continue from where it stopped. A search hit is not a read.
- **Done when** the 2.5 `SKILL.md` is read to its last line, with the playbook sections the take needs and `VFX-PIPELINE.md` Stages 4–5, then our three files.

## Every generation

Takes, grids, frames, sheets, plates and music tracks all go the same way:

0. **Plan step**, only where it is on (§ Run cards and asking, **The plan step**): a short plan and the box, before you write the prompt.
1. **Spec**: write the generation spec (one JSON object, or a list for a batch) per [`SHOTS.md`](SHOTS.md) or [`SCRIPT.md`](SCRIPT.md). Its `prompt` names a Prompt, `"prompt:<name>"` (§ Prompts).
2. **Price**: `reminiscor-director project price <p> <spec>`. It checks and prices, writes nothing, and returns `priced`, the id of exactly this run. Fix every FAIL quietly and price again; fix a WARN or say why it stays. The creator sees nothing until it passes. Read each item's `prompt_as_sent`: the text the partner node really gets, with `added` the text the workflow puts around your prompt. When it adds text, read it; a sheet's template carries the Look by itself ([`SCRIPT.md`](SCRIPT.md) § Sheets and plates). Every prompt carries the Look from the fixed facts ([`SCRIPT.md`](SCRIPT.md) § 3).
3. **Run card**: before every run, with no exceptions, the creator sees what will be generated, its cost, a short recap and the Prompt it runs (§ Run cards and asking). One card per batch. When `price` says `asks: false` (asking is off for every item), only the box is left out.
4. **Run**: `reminiscor-director project gen <p> <spec> --priced <id>`, only after the creator's yes to that card (its button or a typed go-ahead); with asking off, `reminiscor-director project gen-auto <p> <spec> --priced <id>` right after showing the card. `<id>` is the `priced` of the `price` the card showed. Refused because the run changed (a file edited, a newer sheet, an old button): price again, show the new card and ask again. The id says the run is the priced one, not that the creator said yes. An id runs once: after a run, `price` gives the same run a new id (`ran_before` names the earlier batches), so running it again needs a new card and a new yes. Only a run that failed before the partner accepted it keeps its id.
5. **Wait in the background**: run `reminiscor-director project jobs <p> --wait --batch <b>` (`gen` prints the batch id) as a background command or a monitor, never blocking the chat. Tell the creator they can keep talking and that results show on the shot page as they land; meanwhile work on what they say. Report when the batch settles.
6. **Show**: what came back, how it went against what was asked, and the shot page (`page` in `gen`'s result, or `status --shot N`). With asking off, also this run's cost and the spend so far.

`gen --twin` runs the free test twins: only to check that a new or changed library workflow works, never for the creator's runs. Twin work costs $0, makes no asset version (a twin sheet or plate adds nothing to refer to) and is hidden unless the read passes `--twin` too (`status --shot`, `shot panels`, `shot output`, `timeline`, `render`).

## Prompts

Every prompt is a **Prompt** in the project: a text with a name and versions, which the creator sees on the Canvas and can point at, and which a take made from an older text keeps. The specs in the other files show the text in `prompt` to say what it holds; you save that text as a Prompt and write `"prompt": "prompt:<name>"` in its place.

- **Change the prompt** when the creator asks for a change, or a result shows a defect its text caused: edit the Prompt the run used, never make another. Read it (`reminiscor-director project prompt show <p> <name>`, `text`), change what is asked, a word or a whole paragraph, in that text, and save the **whole** text: `reminiscor-director project prompt edit <p> <name> --file <work>/<name>.txt`. It becomes the next version (`chase@3` → `chase@4`), and `prompt:<name>` runs it from now on; takes made from the old version keep theirs. `edit` refuses a name that doesn't exist: check the name with `prompt list`.
- **A new Prompt** only for another variant the creator asks for ("try a version where he hides"), or for a task that has none yet: write its text to a file and `reminiscor-director project prompt new <p> <name> --file <work>/<name>.txt --shot <N>`, `name` a short slug for what it is (`s3-sniff`, `chase-hide`). Pass `--shot` for every prompt written for a shot: its card lands in that shot's frame at once; leave it out only for one of no shot (a track, a sheet). An existing name is refused: that one is edited.
- **Never paste a Prompt's text into the chat**: it is on the Canvas. When you write or change one, name it and its version and say in one line what it holds or what changed ("s3-sniff v2: she digs with both paws now"). The whole text only when the creator asks for it, or when no Canvas is open (an agent with no browser).
- **An empty Prompt**: the creator can make one on the Canvas and hand you its ref ("write prompt-2: the chase"). Fill it with `prompt edit`; a run with an empty Prompt is refused.
- `prompt list <p>` (and `prompts` in `status`) lists them, with the name the creator sees (`shown`) and the generations each version made (`prompt show`). `"prompt:<name>@<v>"` runs an older version, when the creator wants it back. When the creator renames one: `prompt rename <p> <name> "<title>"`; the name in refs stays.
- Text written straight into a spec still runs and is saved as a new Prompt (`s<shot>-p<k>`), so a run is always made from one; the next change is an `edit` of that one.

## Run cards and asking

**By default you ask before every generation**, frames included. The card is your message and, as the last thing in the turn, a box with two buttons; `gen` runs only after the creator says yes to it. The message comes before every run, asking on or off; the box is the only approval the creator ever gets, never a permission prompt for a command.

In one message:

1. One line per item: what it is and what it costs (`Shot 3 storyboard, ~$0.06`), in plain words, with no workflow ids, versions or refs; a take's line names its resolution when it isn't the project's. `≈` or `~` when `estimate` is true; `price unknown` with the partner nodes from `cost.basis` when `usd` is null. For a batch, then the total (`+ N unknown` when `unknown` lists items). Then `project so far:` (`spend.usd`, `+ N priced unknown` when `spend.unknown` lists runs: never count them as $0).
2. What else the creator must know: **NEW WORKFLOW** on an item listed in `new_workflow`; "again after g41, which may have been charged" on a run again after such a failure; a style reference attached ("+ style ref manga_page@1").
3. For each item, the **recap**, in the creator's language, from `price`'s `recap` and your own lines:
   - **References**: one line each from `recap.references`: the name and what it is used for, shortened ("winter side plate v3: the place and the camera, kept exactly"). A reference with no `use` has no role yet: fix the prompt first.
   - **Stages** (a take): one line each that you write from the prompt: the seconds, the action, `→` the end state ("0–2 s sniffs the snow → nose in the snow").
   - **Camera · Sound** (a take): a few words each that you write.
   - **Changed since take N** (a take, when `recap.changed` is not null), from `recap.changed`: references swapped, the length, the stage count, "stages rewritten", the lines added and removed. Only `against` means the same prompt as take N: say so. Always in this place, never moved to the top.
   - **Checked**, the last line of the recap, right above the Prompt line, never before the card: one short line in italics, plain Markdown with no HTML (`<sub>`, `<small>`, `<span>` …: they show as raw tags in the desktop app). First `recap.standard.present` with ✓ (a `missing` one is a FAIL: fix it first), then, after `—`, at most 3 rules of `read` that mattered for this item, a few words each; when none did, the ✓ part alone. For example: `*✓ описание · лист · Look · NO BGM — один щенок в каждом виде, роли картинок*`. Before the card, confirm each rule in `read` (`PROMPT-RULES.md` names them) and fix any it breaks.
4. Each item's **Prompt**, below its recap: its name and version from `price`'s `prompt` (`chase v4`, its `shown` name and `v`; a new one from text in the spec: "a new prompt"), and what changed since the version the last run used when you edited it ("v4: he hides behind the car, not the tree"). The full text lives on the Canvas: paste `prompt_as_sent.text` in a plain code block only when the creator asks to see it. No `<details>`: it doesn't render in the desktop app.

Frames, grids, sheets and plates get the same card without the parts they have no data for.

Then, unless asking is off for every item, **the box**, one per batch. Never `AskUserQuestion`: it adds `Other` and `Skip` and the creator's typed text on `Other` reads as a plain no.

- **In the Claude desktop app** (`mcp__ccd_turn__wrap_up` is among your tools): the turn ends with that call, after the complete message, with `ask` the question, what and how much (`Run shot 3 storyboard, ~$0.06?`, at most 100 characters), and `actions` two reply buttons, `Run, ~$0.06` and `Not now` (at most 24 characters each). The `recap` is one short line. The app expects your closing message after the call, so write the whole card there, after `wrap_up`, so that it is complete and readable before the buttons; check this order in the app.
- **Without the box** (Grok, OpenCode, Claude Code outside the desktop app): end the card with the plain line "Reply go to run, or say what to change".

- **A yes** is the `Run` button, or a typed go-ahead ("go") for this exact card, shown with this price and Prompt version. A "go next" said before they were shown is not.
- **A yes is for exactly that run.** If the prompt, inputs, settings or price change after it, show the new card and ask again; `gen --priced` refuses a changed run, so an old button can't start a different one.
- **`Not now`, a closed box and no answer are a no.** Don't run `gen`.
- **Typed text is an instruction**, not a no: apply it ("change the plate first", "generate again"), price again and show the new card. Never ask a second multiple-choice question; if it is truly unclear, one short question in plain text.

**The plan step** is off unless the creator asks for it in plain words ("show me the plan first", "plan first for takes", "for shot 3"): `reminiscor-director project ask <p> on --step plan [--kind K | --shot N]`; "no more plans" is `off` with the same scope. Never suggest it. It is on for an item when its most specific plan rule (in `status`'s `ask`, `step: "plan"`) is on **and** asking is on for it; with asking off there is no plan step either.

When it is on, before writing the prompt, send a short plan: what happens, which references, how long ("Take 3 of shot 3: she sniffs the snow, then digs. Plate v3 + sheet. 5 s."), one line per item for a batch. End the turn with the same box as a Run card, one per batch: `ask` "Write this prompt?" and the buttons `Yes` and `Not now` (without the box, "Reply go to write it, or say what to change"). A yes lets you write the prompt, price it and show the Run card as usual, which needs its own yes. Typed text changes the plan: show the new plan and ask again. `Not now`, a closed box or no answer is a no.

**Switching asking off** is the creator's call, in plain words, and you never suggest it: "don't ask for frames anymore" → `reminiscor-director project ask <p> off --kind frame`; "stop asking for this shot" → `--shot N`; "stop asking" → no scope. Their words are enough: run it, then say what is now off and how to switch it back. "Ask again" is `ask <p> on` with the same scope. Asking off drops the box and the wait for a yes, never the message: what, cost and the Prompt still come first, in the message before `gen-auto`. `gen-auto` refuses a batch with any item whose asking is still on; show that item a card and run it with `gen`.

There is no budget: no limit, no warning. The figures are there so the creator always knows what they are spending.

**Comfy API key**: paid generations need the creator's Comfy API key; free twins and `ping` don't. When `project balance` says there is no key or Comfy refused it, or a paid generation fails for the key, send the creator to http://127.0.0.1:8765/settings: they paste the key there (from platform.comfy.org → API Keys), and it works at once, no restart. Never ask for the key in the chat, and if they paste one there, tell them to put it on that page instead.

**Credits left**: when the creator asks how much is left, and only then, run `reminiscor-director project balance` and answer in plain words, in dollars (`total`; mention `subscription` only if they ask where it comes from). It is the whole Comfy account's balance, not this project's. With `known: false` say the balance is unknown and why (`reason`), and carry on: it stops no generation.

## When a generation fails

A failed run is never run again by itself, with asking off too: tell the creator the error and what it may have cost, and run it again only when they say so, on a new card.

`jobs` shows `failure` (`before` or `after` the partner accepted it), `refused` and `cost.may_be_charged`; `jobs <p> ID…` also shows each one's `prompt`, `inputs` and `settings`, so a track or sheet that worked can be the model for the next.

- **Before** (ComfyUI unreachable, validation, the partner's rate limit): $0. Nothing runs again by itself.
- **After** (timeout, provider error mid-run): counted at its estimate and may have been charged. The new card says so.
- **Refused** (content filter, a realistic face, copyrighted sound): rewrite the prompt to avoid the reason, say what you changed, and show a new card. A refused generated sound gets the offer of the take with sound off.

When a run fails oddly or a result is wrong in a way its prompt doesn't explain, say so plainly to the creator and describe the symptom before changing the approach.

## Bug report

When the creator asks for a bug report ("make a bug report", "баг-репорт", "write it up for the dev"), give them one fenced code block, tagged `text`, that they paste to the developer as it is: nothing they need to edit, nothing outside it they need to copy. The report is about what went wrong in this chat, or what they name; ask only when you can't tell which problem they mean.

Gather it yourself, with as few commands as § `project` allows: `reminiscor-director update --check` for the installed version (when it fails offline, write `unknown`), `status` for what runs, `project status <p>` and `jobs <p> ID…` for the records involved, and the last lines of the log a failing `start` or `setup` named. Then write, in the creator's language with the film terms and the program's own words (errors, fields, commands) in English as they came:

```text
Bug: <one line: what is wrong>

Version: <installed version> · <system: macOS / Windows / Linux> · <agent: Claude Code desktop / CLI, Codex, …>
Project: <id> "<title>" · <where: shot 3, take:3/2, g41, the Canvas, setup …>

What happened:
<what the creator did or asked, and what came back, in a few lines>

Expected:
<what should have happened>

Steps:
1. <the commands or Canvas actions that led to it, in order>
2. …

Error:
<the exact error text, exit code, failure / refused fields from jobs, the log lines: copied, not retold>

Notes:
<what you already tried and what it changed; whether it repeats; the cost if a paid run failed>
```

Leave out a line you have nothing for rather than filling it with guesses, and mark what you infer as a guess. Never put in it the Comfy API key, any other key or token, or the creator's media (pictures, video, sound, a script's full text): name a file by its ref and size instead. Paths into the user's home folder become `~/…`.

## Reading a video

You can't watch a video; a **contact sheet** lets you read one: one picture of its frames in a grid, each cell labelled with its time (`m:ss.s`). Always say "contact sheet", never "sheet" alone (a sheet is a subject's asset role). Make one whenever you need to know what a video shows: the creator's footage, a take, a set's clip, or a file on disk.

```bash
reminiscor-director project contact-sheet <p> asset:walk          # or asset:pack#clips/a.mp4, take:2/3, a name
reminiscor-director project contact-sheet <p> ~/Downloads/raw.mov # a file on disk: nothing in the project changes
```

It prints the path of each contact sheet (`paths`) and each cell's time (`contact_sheets[].times`); open the file to look. It is $0, makes no record and no Canvas card, and the same call gives the file made before. The default fits the whole video into 48 cells; choose the frames for the task: `--every S` (a frame every S seconds), `--count N`, `--in S --out S` (one stretch, to look closer), `--scenes` (a frame at each cut, labelled with its start: find where shots begin), `--cols C`. Over 48 cells you get several contact sheets: read them all. Each export also puts one beside every video asset (`assets/<name>/<role>-v<v>/contact-sheet.jpg`).

## Discarding and deleting

When the creator rejects a result and wants it out of sight ("that's slop, hide it", "get rid of take 2", "drop that grid"), discard it: nothing is deleted, but it leaves the pages and `status`'s lists, and it can't be a new generation's input (`price` FAILs it as `input-discarded`). The creator can also do it with the discard button on the pages.

```bash
reminiscor-director project discard <p> take:2/3
```

The ref is the result: `take:<shot>/<n>`, `frame:<shot>/<panel>@<k>` (a panel version), a generation id (`g15`: a grid, a page of the film's storyboard, a failed run), a made asset's version (`asset:rex/sheet@1`), or the name the creator gave it. Only a take in a shot's output, and anything the timeline plays (a music track, a sound), are refused: change the output or the timeline first, if the creator wants. What a take or frame was made from is history and discards as usual. A discarded current frame or newest sheet steps back: the panel shows its newest kept version (or none), and `asset:rex/sheet` means the newest kept sheet. Discarding follows no chain: frames and takes made from a discarded sheet stay as they are; say so when it matters. "Bring it back" is `reminiscor-director project restore <p> <ref>`. The pages fold discarded results behind "show discarded"; `status` lists them under `discarded`, and `status --discarded` keeps them in the lists. Don't discard on your own: only what the creator rejects.

**A file or a Prompt** the creator wants removed ("delete that picture I pasted", "get rid of the chase prompt") is discarded the same way: `discard <p> asset:<key>` (a file they supplied: every version of it; `@v` one) or `prompt:<name>`, or its name. It leaves the pages, the Canvas and `status`, and can't be a new input; `restore` brings it back. That is enough for "remove" or "hide".

Delete for good only when the creator asks for it in so many words ("delete it forever", "free the space"), and only a discarded supplied file or Prompt: first say exactly what goes (its name, its versions, that it can't be brought back), wait for their yes, then

```bash
reminiscor-director project delete <p> asset:<key>
```

It is refused for one not discarded yet, for one a take, frame or other generation was made from, or the timeline or a render played (the error names it: say so, and leave it discarded), and for results and subjects, which are never deleted: discard them instead. The file itself stays when another card or project shares it, and one stored or used within the hour goes within the hour; the reply says which. The creator can do the same from the Canvas's *Discarded* panel (**Delete forever**).

## Archive

Only when the creator asks ("put this one away"), and name the project before doing it: `reminiscor-director project archive <p>`; `unarchive <p>` brings it back. An archived project keeps everything and opens by its link, but is off the projects list, and the app refuses to generate or render in it. `reminiscor-director project list --archived` lists them. A project with something running can't be archived yet: say what runs. Projects are never deleted; when the creator asks for that, offer to archive.

## The pages' look

When the creator asks for another look of the pages ("darker", "gothic", "like a film noir", "bigger cards"), change the theme, never the program. A theme is a CSS file laid over the default look, for every project; `theme set`, `add` and `remove` change the open pages at once, without a reload.

1. `reminiscor-director theme list` shows the themes (`default`, the usual look, and the creator's own) and the one in use. When one fits, `theme set <name>` and say so.
2. Otherwise write one. Read `theme show default` first: it lists every variable the pages use (`:root` for every page, `html.canvas` for the Canvas: its ground, frames, arrows and a `--k-<kind>` header colour per kind of card, with `--k-<kind>-t` its text). Set only the variables you change, plus rules on the pages' elements if the look needs them; scope Canvas-only rules under `html.canvas`, since `.card` also exists on the project and shot pages. A theme without its own `@media (prefers-color-scheme: dark)` block is the same in both schemes, which is right for a dark-only look (add `color-scheme: dark` then).
3. Save it in a file of your own, then `theme add <name> <file>` (or `-` for stdin; the same name replaces it) and `theme set <name>`. Name it after the look (`noir`), lowercase with hyphens.

A theme loads nothing: no `@import`, no `url()` but `data:`, so fonts are the system's (`Georgia`, `Baskerville`, `Menlo`…; list fallbacks). A picture the creator gives (a wallpaper for the background) goes in as a `data:` URL, base64, the whole theme at most 2 MB: turn a portrait picture to landscape for the Canvas, and shrink it when it is big; never download one from the web for them. A file that breaks that, or doesn't parse, is refused with the reason: fix it and add it again. Text must stay readable: `add` and `check` print a warning for each colour pair that is too faint on its ground (text 4.5:1, the rest 3:1). Fix every warning before you set the theme, unless the creator asked for that faintness. Then say what changed in a line and that `theme set default` brings the usual look back. To change a theme, edit your own copy (`theme show <name>` gives its text) and `theme add` it again under the same name: that checks it, replaces it, and shows it on the open pages when it is the one in use. The exported viewer keeps its own look.

## Export and import

`reminiscor-director project export <p> DIR` writes a readable folder of the whole project (records, media, a static viewer, and a contact sheet beside each video asset), for a backup, for reading, or for the desktop app. `reminiscor-director project import DIR [--as ID]` makes a new project from such a folder, under its own id or `ID`; it never merges.

## Plugins

When the creator asks for something the director can't do (music from their own samples, for example), run `reminiscor-director plugin list`, and before using a plugin read `reminiscor-director plugin guide <name>` and follow it. To add one the creator names: `plugin add <owner/repo>`, or `plugin add <owner/repo>/<folder>` for a plugin in a folder of a repo (Reminiscor's own are in `reminiscor-vr/reminiscor-director-contrib/plugins/<name>`).

- **Trust is the creator's, on the plugins page.** Anyone can make a plugin, and it runs its own code on their computer at their own risk. A new or updated plugin doesn't run until the creator ticks Trusted on its card at `/plugins`: send them the link and say that in a sentence. Never tick it for them or look for a way around the page. The creator deletes a plugin or a node pack there too (Delete on its card); you can with `plugin remove` or `node remove` when they ask.
- **Secrets only on that page.** A plugin's own API keys are typed there; if the creator pastes one into the chat, don't use it, and tell them where it goes. Other settings: `plugin config <name> key=value`.
- **Paid commands work like generations:** `plugin price`, the Run card, and `plugin run … --priced <id>` only after the creator's yes (§ Run cards and asking).
- **Inputs from the project, so the Canvas shows what was made from what.** Add the creator's files to the project first (`project add`), then give them to a plugin as `asset:<name>` (`--tracks asset:drums`, with `--project`); the plugin gets each as a file named after the asset. The asset the run makes records the plugin, command, settings and every input, and the Canvas draws a line from each input to it, with the run in its ⓘ. A path from the disk works too, but it has no card to draw a line from.
- `plugin run <name> <command> --<input> <value> … --project <p>` puts the files it makes into the project as assets, named after the plugin and its first input file (`sampler_drums` from `drums.mid`); a run on the same file again is that asset's next version. `--asset-name <name>` names it yourself: give one when the creator calls the piece something (`chase_theme`).
- **ComfyUI workflows of a plugin** (`plugin list` shows them under `comfy`): `plugin workflow <name> <workflow> --project <p>` adds it to the project as `<name>-<workflow>`; then use that name as a spec's `workflow` and price, show the Run card and gen as for any workflow. If it says ComfyUI must restart, ask the creator before `stop` and `start`; if a node failed to load, tell the creator what the log line says and don't work around it.

## A template for the site

When the creator wants a finished project made into a template for Reminiscor's site (a style customers can order), run `reminiscor-director guide pipeline` and follow what it prints. If it says this build has no such guide, tell the creator this program can't do it and that Reminiscor can.
