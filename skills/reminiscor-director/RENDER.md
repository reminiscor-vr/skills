# Timeline and render

The creator says it in plain words: "let's assemble the film", "let's render". "Timeline" is our word, not theirs. Rendering is free: preview as often as it helps.

**Don't rebuild or show the whole cut unasked.** When a shot gets an output, add it to the saved timeline quietly (an entry in its place by the script) and say so in one line; render a preview only when the creator asks, or a one-shot preview (`--shot N`) for the shot you worked on.

**Render whenever the creator asks.** It costs nothing. Never skip or refuse a render on your own reading of the timeline: it plays each shot's output as it is now, so the film changes when an output does, though the timeline itself didn't. Only the program knows: `status` and `timeline` print `same as render r3 (final)` or `changed since render r3 (final): shot 1's output, audio track music`, and `render` prints `the same film as r3` when nothing the film is made from changed. Say that in one line when the program prints it, never as a reason not to render.

## 0. A free animatic first

When every shot has its storyboard and no take is paid for yet, offer an **animatic** once: each shot's panels as still takes, assembled into a preview, to check pacing, voice-over and music before any money is spent. It costs nothing. If the creator says no, go to the takes ([`SHOTS.md`](SHOTS.md) § 4).

A still take is a take the app's ffmpeg makes from one picture, held for `--seconds` (3 by default), with an optional move. Make one batch per shot, one still take per panel with a picture, in the storyboard's order:

```bash
reminiscor-director project take still <p> N --panels [--seconds S] [--zoom A B] [--center x,y x,y] [--ease in-out]
```

It prints the Run card's figures (`$0.00`) and a `priced` id; show the card and ask as for any generation ([`SKILL.md`](SKILL.md) § Run cards and asking), then queue it with the same arguments and `--priced ID`, and wait with `jobs <p> --batch B --wait`. `--from REF` makes one still take from one picture (`frame:2/1`, `panel:g12#4`, `asset:…`).

Pick the numbers yourself, per take, from what the beat needs, and never write ffmpeg:

| The beat | Settings |
|---|---|
| a held moment, a title | no move (the defaults) |
| tension, a push in | `--zoom 1 1.08` |
| a reveal, a pull out | `--zoom 1.1 1` |
| a look across the picture | `--zoom 1.2 1.2 --center 0.4,0.5 0.6,0.5` (the centre stays inside the picture: at zoom z, from 1/(2z) to 1 − 1/(2z)) |
| a quiet drift | `--zoom 1 1.04 --center 0.5,0.5 0.52,0.49 --ease in-out` |

Give each panel's beat its time with `--seconds`; split a shot into several `take still --from` calls when its panels need different lengths or moves. Then propose each shot's output as its still takes in order (`shot output <p> N 1 2 3`), and the creator approves. Propose and save the timeline (§ 1) and render a preview: that is the animatic. Captions (§ 2) and tracks work on it as on the film.

**Going to film** is an output change: a generated take replaces a shot's still takes where motion is needed; shots that work as stills may stay. The timeline keeps its entries.

## 1. Propose

```bash
reminiscor-director project timeline <p> --propose > <work>/timeline.json
```

Shots in script order (by their part's first scene), each with `sound` `mix` and its own effects, the saved list's effects in their places and the saved tracks kept; a first proposal ends with `mix_tracks` and `watermark`. It saves nothing. Shots with no output are left off and named in `left_off`: tell the creator which, and why.

Save it and render a preview:

```bash
reminiscor-director project timeline <p> --set <work>/timeline.json
```

```bash
reminiscor-director project render <p> --preview
```

`render` waits and prints the film's path and `page`: the Canvas with the timeline card in view, its player on the new render. Open it for the creator (SKILL.md § Pages). Done when the creator has the preview.

## 2. Adjust, preview again

Edit the timeline JSON (`reminiscor-director project timeline --help` has the format), `--set` it, preview again.

The timeline is **one list** of entries (shots) and **effects**, read from top to bottom. **An effect on the list acts on everything above it; inside an entry's `effects`, on that entry only.** Effects: `caption`, `fade_in`, `fade_out`, `titles` (cards with time of their own), `watermark` (finals only) and `mix_tracks` (where the tracks come in; one, after the last entry by default). Nothing is added by itself. Effects aren't entries: anchors count shots only.

Their words map to:

| The creator says | Change |
|---|---|
| "put shot 3 before shot 2", "play shot 1 twice" | reorder or repeat the entries |
| "drop the second shot" | `{"shot": 2, "bypass": true}`: it keeps its place and output, the render skips it, its own effects with it |
| "cut the last 3 s of the chase" | the chase shot's **output** (`shot output`, [`SHOTS.md`](SHOTS.md) § 5), not the timeline |
| "only the music under the chase" | the entry's `sound`: `alone` (tracks silent under it) or `mute` (its own sound off); `mix` is the default |
| "the chase a bit quieter", "shot 3 louder" | the entry's `gain_db`: `{"shot": 4, "gain_db": -3}` (§ 2, Volume) |
| "music down under her line", "quieter music here" | the music track's `volume` points around that moment (§ 2, Volume) |
| "put «Порядок» from the chase to the end", "music from 0:12 for 40 seconds" | a track (below) |
| "write STEP 1 · KEY over the second shot", "a caption under the chase" | inside that entry: `{"shot": 2, "effects": [{"caption": {"text": "STEP 1 · KEY", "sub": "…"}}]}`; `sub` (a smaller second line) is optional |
| "fade between shots 2 and 3" | `{"fade_out": {"seconds": 1}}` on the list right after shot 2, and `{"fade_in": {"seconds": 1}}` inside shot 3's `effects` |
| "fade in at the start" | `{"fade_in": {…}}` inside the first entry (on the list it does the same: the start of everything above it is the film's start) |
| "fade out at the end", "end on black" | `{"fade_out": {"seconds": 2}}` (2 when they give none) on the list after the last entry. Below `mix_tracks` it fades the music too; above it, the music plays on |
| "title cards at the end" | `{"titles": {"text1": "…", "text2": "…"}}` (`text2` optional) after the end's fade |
| "a card after the second shot", "an intro card" | `{"titles": {"text1": "Two years later"}}` on the list right after shot 2, or first on the list. The shots after it start later; anchored tracks follow their shot |
| "keep the watermark over the fade" | `watermark` **below** the `fade_out` (the usual end: `… mix_tracks, fade_out, titles, watermark`) |
| "no watermark on the last shot" | `watermark` on the list right **above** the last entry |
| "no watermark" | remove `watermark` |

After a change to the effects, **say the order back in plain words**, top to bottom: "shot 1, shot 2 fading to black, a card «Two years later», shot 3 fading in, the music, the end fades, the watermark over all of it". If `timeline` prints a warning (two watermarks over one part), say it and fix it.

Previews skip the watermark, and title cards with no shot after them; the final draws everything.

**Tracks**: an audio asset placed by `start` and `end`, `start` and `length_s`, or `start` alone (to `mix_tracks`: the end of everything above it). A bound is seconds, or an anchor to an entry (`{"entry": 3, "edge": "start"}`, entries counted from 1, bypassed ones too), so reordering keeps the creator's intent: prefer anchors whenever the creator names a shot. `gain_db` and `fade_in_s` / `fade_out_s` default to 0 dB and 1 s. Tracks may overlap.

- A creator's music file: `reminiscor-director project add <p> <file> --name poryadok --role audio`, then `"asset": "poryadok"`.
- A source video's own sound ("keep the sound of my clip under it"): the video asset itself as the track's `asset`, with no ffmpeg by hand. `from_s` is the second of the file its sound starts at, for a film that uses only part of the clip (it works for music files too). For a continuous original sound set `fade_in_s` and `fade_out_s` to 0.
- Generated music: a `track` generation on a Run card ([`SKILL.md`](SKILL.md) § Every generation): `{"kind": "track", "asset": "chase_theme", "prompt": "…", "settings": {"duration": 40}}` (`gen_music.v1`). Its prompt takes at most 1000 characters (`price` fails a longer one, `[prompt-length]`). The track lands as the asset's next version.

Takes carry their own diegetic sound with `NO BGM`; music comes only from tracks.

**Volume.** Three places, from the narrowest:

- **A piece of a shot's output** ("the bark in the middle is too loud", "no sound on the second half"): after a comma in its brackets, `shot output <p> 4 '4[-1.5]' '4[1.5-3.0,-6dB]' '4[3.0-]'`, or `4[3.0-,mute]`, `4[,-3dB]` for a whole take ([`SHOTS.md`](SHOTS.md) § 5). It plays wherever the shot plays; neighbouring pieces at different levels ramp over 0.15 s.
- **An entry** ("shot 3 quieter"): `{"shot": 3, "gain_db": -3}`, on top of its pieces' own (-6 and -3 make -9).
- **A track's volume line** ("music down under her line", "quieter here"), as in DaVinci: points `{"at": …, "db": …}`, a straight line in dB between them, the nearest point's level before the first and after the last, on top of `gain_db` and the fades. Down 15 dB under entry 4, a second each way:

  ```json
  {"asset": "music", "volume": [
    {"at": {"entry": 4, "edge": "start", "offset_s": -1}, "db": 0},
    {"at": {"entry": 4, "edge": "start"}, "db": -15},
    {"at": {"entry": 4, "edge": "end"}, "db": -15},
    {"at": {"entry": 4, "edge": "end", "offset_s": 1}, "db": 0}]}
  ```

  Anchor the points to the entry when the moment is a shot, so they move with it; seconds (`{"at": 13.0, …}`) for a moment inside one. A softer ramp is points further apart. There is no automatic duck: you place the points.

Levels are in dB, -60 to +24. Usual steps: -3 "a bit quieter", -6 "quieter", -10 to -15 music under speech, `mute` for none. **Ask before setting levels**: propose them in plain words and set them on the creator's yes. **Say what you set back in plain words**, not JSON: "music down 15 dB from 0:13 to 0:16.5, over a second each way", "shot 3 3 dB quieter", "the bark in shot 4 (1.5 to 3 s) 6 dB down".

To choose numbers, measure first; it changes nothing:

```bash
reminiscor-director project loudness <p> r7 0-4.0 4.0-9.5     # a render's stretches; also an asset (music), a take (take:2/3)
```

It prints each stretch's mean and peak (dB below full scale) and the RMS level per second (`null`: silence). Speech or music sits around -20 to -30 mean; a gap of 6 dB is plainly quieter. Compare the stretches, compute the gains, propose them, and after the preview measure again if the creator asks whether it's even.

## 3. Final

"Render final" is the end; there is no separate sign-off. Once the creator accepts the film, your work on it is done: further checks and renders wait for them to ask.

**The AI caption.** The watermark is the logo, and under it, if the project has one, a small "made with AI" caption. A new project has none. Before a project's first final (`renders <p>` lists no final yet), ask the creator whether to add it, and in which words: `cz` and `en` are the stock ones, any other language takes the creator's own words (offer a short line in that language and let them change it). Store a yes; a no needs nothing. Later finals don't ask again:

```bash
reminiscor-director project ai-caption <p> en              # or cz, or "сделано с ИИ", "made with ❤️ and AI", or off
```

Emoji are drawn in colour. A character neither of the watermark's fonts has is refused with its name: offer the words without it. `status` shows it as `ai_caption` (null: off). The creator can change it at any time; it applies to finals rendered after the change, so render the final again for the film to show it.

**The watermark's colour.** White by default. On a light film the white logo and caption can't be seen: when the creator asks, or a final's corners are light, offer black, and set it on a yes. Back to white the same way; render the final again for the film to show it. `status` shows it as `watermark_color`:

```bash
reminiscor-director project watermark-color <p> dark       # black; light for white
```

```bash
reminiscor-director project render <p> --final
```

The final is at the project's resolution (short side at least 1080) with every effect on the list, title cards and watermark (with the AI caption, if on) included. Give the creator the film's path and open the page (the Canvas on the timeline card).

**Sources below 1080p.** The final is 1080p or more even when the takes in it were made smaller, so say so: when the takes that play were made below 1080p (the project's `resolution`, or a take's own), pass the lowest of them with `--source-res`. It changes nothing in the film; it marks the name the film is saved under (`….009.480p.mp4`). Takes at 1080p need nothing:

```bash
reminiscor-director project render <p> --final --source-res 480p
```

**The frame rate.** A render plays at its clips' own rate (`fps` `source`, the default: the rate that plays longest when the takes differ), so 30 fps takes stay 30 fps. When the creator asks for another (25 for PAL, 24 for a film look), set it for the project, or for one render; `status` shows it as `fps`, each render's record as `timeline.fps`:

```bash
reminiscor-director project fps <p> 25                     # or 24, 30, 29.97, source
reminiscor-director project render <p> --final --fps 30    # this render only
```

`reminiscor-director project renders <p>` lists renders; `renders <p> r7` shows one with its ffmpeg command. `renders <p> r7 --save DIR` copies its film into the folder `DIR` as `<project>.<shots>.<lang>.007.mp4` (with `.480p` and such after the number when it departs from the usual), the name the save button on the Canvas's timeline player gives it too (it opens the app's own Save window, where the creator picks the folder): do it when the creator wants the film as a file in a folder they name. A failed render's `error` holds ffmpeg's last lines: fix the timeline or an output and render again.

## 4. Outside the timeline

Three of video_tools' own tools (the same code Reminiscor's batch pipeline runs) work on one video of the project, with no timeline and no final. Each is $0. A source is a ref (`asset:KEY`, `take:2/3`, a render `r7`, a name) or a video file on disk.

**A watermark on one video.** The logo and the caption, drawn exactly as a final draws them, onto a take, an asset, a render or a file, as a new `source` asset `<name>-wm`. The caption and colour are the project's (§ 3) unless the creator asks otherwise:

```bash
reminiscor-director project watermark <p> take:3/1                       # the project's caption and colour
reminiscor-director project watermark <p> take:3/1 --caption cz --color dark
reminiscor-director project watermark <p> ~/Movies/clip.mp4 --caption none   # the logo alone
```

A whole film still gets its watermark from the timeline (`watermark` effect, final render); this is for a single video.

**Posters.** A still every `--every S` seconds (2), short side `--size PX` (1080), `.jpg` by default; they go under the data folder's `outputs/posters/`, no record. Give the creator the folder; open one to choose with them.

```bash
reminiscor-director project posters <p> r7 --every 1
```

**An edit from DaVinci Resolve.** When the creator hands an `.otio` (File › Export › Timeline › OpenTimelineIO), first list what it uses:

```bash
reminiscor-director project otio <p> ~/Desktop/autumn.otio
```

It prints the edit's length and rate, each source file it shows (`needs N s of it`: the longest stretch any of its clips takes from that source) and the visible pieces, all video tracks combined (the top one wins). Propose a take, asset or render for every visible source, by what each piece shows and how long it needs (a shorter clip turns transparent where it runs out, or is cut), and say it as a list. On the creator's yes, check, then build:

```bash
reminiscor-director project otio <p> autumn.otio --map "Video 65.mp4=take:2/1" --map "ComfyUI_00098_.mp4=take:3/2" … --check
reminiscor-director project otio <p> autumn.otio --map … [--audio clips] [--size 1080x1920]
```

`--check` changes nothing and prints each piece with its clip and every warning (mixed sizes or rates, clips that run short, Resolve settings it doesn't draw: keyframes take their static value, Dynamic Zoom and Retime are ignored); say the warnings. The build keeps each piece's in-point and length and its Transform and Cropping from Resolve, at the first clip's size unless `--size`; sound is off unless `--audio clips` (each piece's own sound, hard cuts). The film is a new `source` asset named after the `.otio`: give its ref, and it can go into a shot or on the timeline like any asset.

