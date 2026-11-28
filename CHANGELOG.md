# Changelog

## 0.1.11 — 2026-11-28

- Music tracks: a track prompt longer than the music model takes (1000 characters) is now caught on the Run card, before anything runs. A track the model turns down for its prompt's length, or another check of its own before it starts, no longer counts toward your spend or shows as "may have been charged". Claude can now read back the prompt and length of a track that worked, to make the next one in the same style.

## 0.1.10 — 2026-11-28

- Partner nodes priced by the second, such as the Flux and Clarity video upscalers, now show a price on the Run card (rate × the clip's seconds) instead of "price unknown". A run whose price can't be known is no longer counted as $0 in your spend: the project list, project and shot pages and Claude's summaries show it apart, as "+ 1 priced unknown".

## 0.1.9 — 2026-11-28

- The project and shot pages now update by themselves as Claude saves the script, facts, subjects, assets, takes and renders, and only the part that changed is redrawn: you keep your place on the page, an open picture or video in the viewer, and a video you are playing. Before, a page could stay stale or reload itself every half minute.

## 0.1.8 — 2026-11-28

- The director now has a license: it is Reminiscor's proprietary program, for people with a written agreement with Reminiscor. The first time you use it after this update, Claude shows you the gist of the license and asks you to accept it; on your yes it accepts it for you and carries on. Claude can show the full text, and the list of open-source parts the program contains, any time.

## 0.1.7 — 2026-11-28

- Emoji in the "made with AI" words under the logo are drawn in colour ("made with ❤️ and AI"), no longer as a box. A character the watermark can't draw at all is refused when you set the words, with its name.
- The Run card now warns when a Seedance 2.5 take packs too much into its length (more than about 3 actions in 5 seconds, or several stages in a short take), the main cause of morphing: Claude suggests a longer take to cut from, merging actions, or Seedance 2.5 Flash for a short shot. It is a warning only, and you can still run the take.

## 0.1.6 — 2026-11-28

- Final renders work again: the watermark's logo and the font of titles, captions and the watermark were missing from the program, so every final with a watermark failed with "No such file or directory".

## 0.1.5 — 2026-11-28

- The watermark can be black: for a light film the white logo and words can't be seen, so ask Claude to make the project's watermark black (or white again) and render the final again. It stays white unless you change it.
- The small "made with AI" words under the logo are now a setting of each project, off for a new one. Before your first final Claude asks whether you want them, and in which language: Czech and English have stock words, and for any other language (Russian, for one) you choose the words. Change them any time and render the final again. Projects made before keep their words.
- ComfyUI is updated to v0.46.4, with the newest Seedance, GPT Image and Sonilo nodes: the next `setup` reinstalls ComfyUI's packages, which takes a few minutes. Your models, inputs and node packs stay. The Run card prices music at Sonilo's new rate (about $0.19 a minute, was $0.15).
- Prices on the Run card now always come from ComfyUI's own price formulas, the ones ComfyUI shows on each node: Kling 4.0, Nano Banana, Seedance 2.5 Flash and 4k and every other partner node are priced, instead of showing $0 or 'price unknown'. A Seedance take with reference videos, and an edit, is priced by the seconds of its reference videos as well as its own (≈), close to what Seedance charges, not the upper end ComfyUI shows. When ComfyUI isn't running, the price shows as unknown.

## 0.1.4 — 2026-11-27

- The director runs on Windows x64 and Linux x64 as well as the Mac: the plugin downloads the program for your system, and setup installs ComfyUI with the CUDA torch when there is an NVIDIA GPU, else the CPU one.
- On project and shot pages the badges under the title no longer touch the card below them.
- Claude stops asking "allow this command?" before every director command: the first time, it offers to allow the director's commands once, in Claude Code, Grok, OpenCode or Codex. Paid runs still wait for your yes on the Run card.

## 0.1.3 — 2026-11-27

- A page for your Comfy API key, at http://127.0.0.1:8765/settings: paste it there and paid generations work at once. The projects page reminds you while there is none.
- Setup no longer fails on a clean Mac with `CERTIFICATE_VERIFY_FAILED` while downloading ComfyUI.

## 0.1.2 — 2026-11-27

- The plugin's skill is the whole director: Claude makes films with it, from a story to the rendered film.
- Setup installs Reminiscor's shared ComfyUI nodes.
- Claude installs the ComfyUI node packs a workflow needs, from GitHub at a fixed commit (`reminiscor-director node add`), into your data folder: updates keep them.
- The director runs in the program: projects, shots, generations and renders with `reminiscor-director project`, and their pages at http://127.0.0.1:8765/projects.

## 0.1.1 — 2026-11-27

- New versions are built and published automatically.

## 0.1.0 — 2026-11-27

- First release for Mac: `setup` installs ComfyUI and ffmpeg, `start` / `stop` / `status`, and `ping` checks that everything works.
