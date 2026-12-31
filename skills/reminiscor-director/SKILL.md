---
name: reminiscor-director
description: Make a film with Seedance 2.5 from a creator's story and files, as a project in the reminiscor-director program on this machine: a script, then shots storyboarded and generated as takes, then a timeline rendered into the film; or another kind of project from a recipe (photos, a reel, an edit of their videos). Use when the creator wants a film made from a story, names a kind of work to make (photos, a reel, a cut of their footage), wants a project's script, shots, takes or render continued or changed, or wants the director set up, started, checked or updated.
allowed-tools: Bash(${CLAUDE_SKILL_DIR}/scripts/reminiscor-director *)
license: Apache-2.0
compatibility: Requires the proprietary reminiscor-director CLI (see LICENSE-PROGRAM). Use of the CLI requires a written agreement with Reminiscor.
---

# Seedance director

The director is the `reminiscor-director` program on this machine. This skill only says how to reach it; how to work with it is the program's own **guide**, which ships with it and changes with it.

## Calling the program

In this skill, `reminiscor-director` means the script in this skill's base directory: run it by its full path, quoted, as `"<base directory>/scripts/reminiscor-director" <command>`. It runs on a Mac (Apple Silicon), Linux x64 and Windows x64, and needs no git anywhere. On Windows the script runs in Git Bash where there is one; where the agent's shell is PowerShell or cmd, run `"<base directory>/scripts/reminiscor-director.cmd" <command>` instead, the same in every other way, and read `reminiscor-director.cmd` for `reminiscor-director` below and in the guide.

Run each command alone, exactly as `"<base directory>/scripts/reminiscor-director" <command>`, with no `cd`, env prefix or pipe in front, in the Bash tool (or the `.cmd` in the agent's shell) and with forward slashes on Windows too.

**The first call** downloads the program and runs `setup`, which installs ComfyUI, torch and ffmpeg: several minutes and a few GB, so run it in the background and tell the creator. Later calls start at once. `reminiscor-director setup` installs or checks everything and is safe to run again.

Only when the creator asks for an install without ComfyUI (for a Story or prose, their own drawings or an edit of their own videos), make the first call `reminiscor-director setup --no-comfy`: the same, without ComfyUI and torch. Later `setup` and `update` keep that choice. Never offer it on your own.

## The guide

Before working, run `reminiscor-director guide` and follow it: it is everything else this skill used to say (the creator, projects, shots, generations, Run cards, renders), and it names its topics (`reminiscor-director guide render`, `guide shots`, …), which you read when it says to. After the chat is summarized, read it again.

When the program says the guide changed since you read it (a line on stderr after an update), run `reminiscor-director guide` again before the next step.

When `reminiscor-director guide` answers with a usage error (an older program knows only `guide pipeline`), the program is older than this skill: update it (§ Updates), then run `guide`.

## The program won't run

- **Exit 3**: the license is not accepted (§ The license). Nothing runs before it, `guide` included.
- **Exit 2**: the app isn't running. Run `reminiscor-director start` (it starts the app, and ComfyUI when it is installed, about a minute the first time) and retry; when it fails, read the log it names and say in one sentence what is wrong.
- **A refusal with `"state"` in its JSON** is about ComfyUI; go by that field, not the words. `"down"`: ComfyUI is installed and not running: run `reminiscor-director start` and retry. `"absent"`: ComfyUI is not installed. Tell the creator that what they asked for needs it, and that installing it takes several minutes and about 5 GB; only on their yes, run `reminiscor-director setup --comfy` in the background, then `reminiscor-director start` (the app needs no restart), and retry.
- **The first call or `setup` fails** (no network, no space, a download refused): say in one plain sentence what it printed, and run `reminiscor-director setup` again once the cause is fixed; it fetches only what is missing.

## The license

The program is proprietary: only people with a written agreement with Reminiscor (employment, contractor or user agreement) may use it. Until the creator accepts its license, every command but `setup` refuses with **exit 3** and a message naming `eula.txt` in the data folder. Then:

1. Tell the creator in two or three plain sentences, in their language: the director is Reminiscor's proprietary program; they may use it only with a written agreement with Reminiscor; using it means accepting its license, which Reminiscor's people have through their contract. Offer the full text (`reminiscor-director --license`) and, when they ask, show it.
2. Ask whether they have such an agreement and accept the license, with the buttons `Accept` and `Not now`. Never decide this for them and never accept on your own.
3. Only on their yes, run `reminiscor-director --accept-license`, which writes `eula.txt` for them, then run the refused command again. On no, stop and say the director can't run without it.

A new version of the license asks again, the same way. `reminiscor-director --third-party-licenses` lists the open-source parts the program contains.

## Commands without a prompt

A permission prompt before every command wears the creator out and guards nothing: the Run card and `--priced` guard the money (the guide: § Run cards and asking). In Claude Code this skill's `allowed-tools` lets its commands run without a prompt only in the turn that loads it; later turns ask again unless the agent has an allow rule.

So the first time the agent asks before a `reminiscor-director` command, or when you run `setup`, check the agent's user config below. When the rule is not there, say in one plain sentence that the agent can stop asking before the director's commands, and on yes add that one rule. Create the file when it is missing, keep everything else in it, and add nothing broader than the director's script; the agent may ask once before you change its config. Never add a rule for anything else, and never one without the creator's yes.

| Agent | File | Rule |
|---|---|---|
| Claude Code | `~/.claude/settings.json` | `"Bash(*/scripts/reminiscor-director *)"` in `permissions.allow` |
| Grok | `~/.grok/config.toml` | `"Bash(*/scripts/reminiscor-director *)"` in `allow` under `[permission]` |
| OpenCode | `~/.config/opencode/opencode.json` | `{ "action": "shell", "resource": "*/scripts/reminiscor-director *", "effect": "allow" }` at the end of the `permissions` array |
| Codex | `~/.codex/rules/default.rules` | `prefix_rule(pattern = ["<base directory>/scripts/reminiscor-director"], decision = "allow")`, with the script's full path; restart Codex after |

On Windows the paths start at `%USERPROFILE%`, a rule for the `.cmd` names `reminiscor-director.cmd`, and the OpenCode one is `%USERPROFILE%\.config\opencode\opencode.json`. After the rule, say what is now allowed and that paid runs still wait for the Run card.

## Updates

Only when the creator asks to check for them, or when `guide` answers with a usage error:

1. Run `reminiscor-director update --check`. It installs nothing: it prints `... is the latest`, or the installed version, the latest, and the changelog sections in between.
2. When there is a newer version, show it as a card in the creator's language: the two versions and what is new, then the same box as a Run card (the guide: § Run cards and asking) with the buttons `Update` and `Not now`.
3. Only on `Update`, run `reminiscor-director update`. It stops what runs, installs the new program, runs `setup` (it adds only what changed) and starts what was running again. The creator's projects and media stay. When it ends saying the license is not accepted (a new license version, or the first program that has one), follow § The license, then run `reminiscor-director start`.
