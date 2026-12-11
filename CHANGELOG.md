# Changelog

## 0.4.5 — 2026-12-11

- **Change a film's ratio at any time.** Before, the ratio was fixed once the first picture or take was made, and a film that should also go out upright meant starting a new project. Now you can ask Claude to switch it whenever you like (say, from 16:9 to 9:16). Everything new is made at the new ratio and the film renders at it. What you made before stays, and its card on the Canvas gets an **off ratio** mark: such a take still plays in the film, with black bars at the sides or above and below, and such a storyboard frame has to be drawn again before a take is made from it. Switch back and the marks go away. Character sheets and your own references are not affected.

## 0.4.4 — 2026-12-09

- **A shot cut from many pieces stays readable.** On the Canvas, a shot's output card now shows its pieces as rows of stills that keep their size, each with a one-line label ("3 · take 2"); pieces in a row from the same take share a band. When there are more than four, the line above says how many pieces from how many takes and the film's length; hover it for the full list.

## 0.4.3 — 2026-12-09

- **See a plugin working.** While a plugin runs, the Plugins page shows it under **Running now**: which plugin and command, since when, and the last line it wrote to its log, which changes on its own as the plugin goes. So you can tell a long run that is working from one that is stuck. It leaves the list when it ends. Plugins need no change for this.

## 0.4.2 — 2026-12-09

- **Your films say what they are made of.** After every render Claude now writes the film's details into the file: its title and your name, the project, the program's version, which takes, pictures and sounds it uses, which of them AI made and with which model (Seedance 2.5, GPT Image…), and the standard "made with AI" mark that players and platforms read. Nothing on screen changes and the video isn't re-encoded, so it takes seconds. Claude asks you once for the title and the name to put in, and never writes your prompts or where files are on your computer. `reminiscor-director --version` now says which version you have.
- **A render shows how far it is.** While a preview or a final renders, the timeline card on the Canvas says how far along it is ("r7 final: rendering 42%", with a bar) and moves on its own as it goes, so you can tell a long final is working and roughly when it will be done. Claude sees the same while it waits for the render. A finished or failed render looks as before.

## 0.4.1 — 2026-12-09

- **Big projects' Canvas opens and updates much faster.** A project with many shots and takes used to slow the Canvas down more and more as it grew: with about 2 000 cards it took over 10 seconds to open, and again after every move you made, since the page reloads itself after each change. It now takes about a quarter of a second, and grows only in step with the project. Nothing on the Canvas looks different.

- **Small text changes are quicker.** When you ask Claude to change a few words in a Prompt, the script or the fixed facts ("make the dog black", "3 a.m., not 2"), it now changes just those words instead of reading and rewriting the whole text, and checks back only the line it changed. It still saves a new version you can go back to, and if the words it names aren't in the text exactly once, nothing is saved. Bigger rewrites work as before.
- **Takes with reference videos, and edits, show their exact price again.** The Run card gives the figure Seedance charges, without `≈`, and says how many seconds of reference video it counts (an edit counts its source clip's length twice: once going in, once coming out). Other takes are priced as before.

## 0.4.0 — 2026-12-08

- **Deleting can be undone: it goes to the trash.** Whatever you delete, on the Canvas or by asking Claude, goes to the project's trash first: it leaves the Canvas and the lists, but nothing is lost. Undo (⌘Z) right after ⌫ brings a card back where it was, and the **Discarded** panel shows what is in the trash, each with Restore. Space is freed only when you empty the trash: with **Empty trash** in that panel (it asks first), or when Claude offers it once your film is done and you say yes. Nothing empties the trash by itself.
- **Discard and Delete are two keys on the Canvas.** **D** discards the cards you selected: they stay where they are, greyed, so you still see them, but nothing new is made from them. Press D again (or choose Restore) to bring them back. **⌫** deletes a card when nothing used it, such as a picture you pasted by mistake or a Prompt you never ran: it goes to the project's trash, and ⌘Z brings it back where it was. A card something was made from, and every take, frame or grid (they were paid for), is discarded instead and stays greyed in place; the menu says why. Storyboard frames work as before: ⌫ takes the picture out, then the frame. The **Discarded** panel still lists everything discarded (click a name to find its card), and below it what is in the trash, each with Restore.
- **Old renders can be removed.** In the timeline card's menu you can discard the render shown (it stays greyed in the list and is no longer the one shown first), restore it, or delete it when nothing was made from it (into the trash, with its film). Claude can do the same when you ask. Renders are never removed by themselves.
- **Your camera footage no longer fills the disk.** When Claude adds a video of yours from your computer, the director keeps a lighter 1080p copy to work with (previews, cuts, generations) and leaves your file where it is: a minute of a 33 Mbit/s clip takes about 60 MB instead of 250. The final render reads your original file, at full quality. So keep your clips where they were when you added them: if one is moved, renamed or changed, the final stops and names the file, and putting it back is enough. Previews keep working either way. A video that is already small is kept as it is, and so is a video you drop on the Canvas, whole. Adding a long clip now takes a little while (about an eighth of its length on a Mac); Claude says so while it waits. An exported project holds only the lighter copies and says which originals stay on your computer.
- **No more second copies of your results.** When a generation finishes, the program keeps its file in your project and now deletes ComfyUI's own copy. A plugin run in a project does the same with the files it made. Copies left from before go the next time the app starts. Nothing you only have in one place is touched.
- **A whole project can be deleted.** Ask Claude to delete a project you no longer need, such as a test. Claude first tells you what goes and how much space that frees, and deletes it only after your yes. The project must be archived first, and nothing in it can be running. A file another project also uses is kept.
- **See how much space each project takes.** The projects page, `status` and the project list show how much disk each project's files take. A file two projects share counts in each.
- On Windows, when setup fails because its data folder is in an AppData folder that Claude Desktop redirects ("Missing expected target directory for Python minor version link"), it now says what to do: set `REMINISCOR_DIRECTOR_HOME` to a folder outside AppData and run setup again.
- **"Girl", "boy" and "kid" no longer stop a run.** A character described as a "tiny doodle girl" can be generated now: the Run card only flags the word. Words that mean a child (child, baby, toddler, schoolgirl, little girl, young boy…) still stop it, since Seedance refuses realistic minors.

## 0.3.2 — 2026-12-06

- **Projects come in kinds: recipes.** Say what you want to make ("let's make photos", "a reel, auto", "cut these videos") and Claude starts the project with a recipe that fits: its own steps in order, and the Canvas hints the next one, the way a film's do. A film is still the default, and every project you have is one. `free` is a project with no steps at all: Claude just does what you ask. More recipes come as plugins. Each works in a mode, like a camera: **auto** (Claude asks only the brief and decides the rest, stopping only at the Run card), **default** (it asks the key questions) or **manual** (it asks at every step).
- **The check plugin is now called `slop-check`.** It is the one that finds slop and what's wrong in a take or a frame. Your slides keep their place on the Canvas: they are now in a **Slop check** group, and the old `check` plugin is taken away when the program updates.
- **A plugin can read back a document it saved in your project.** When a plugin's input takes a JSON file, Claude can give it a project's JSON document by its name (`asset:cut_2`), such as an edit the `timeline` plugin saved, instead of a path on the disk. The Canvas then draws the line from that document to what the plugin made. Generations still take only pictures, videos and sound.

## 0.3.1 — 2026-12-05

- **`guide pipeline` is gone.** Turning a finished project into a template for Reminiscor's site is now a separate plugin, which Reminiscor gives to the people who make templates. Without it, Claude tells you that Reminiscor can do it.

## 0.3.0 — 2026-12-05

- **One picture straight from a prompt.** For a reference, a moodboard or a single still, Claude no longer has to write a script, fixed facts, a shot and a storyboard panel first: a project and a prompt are enough. The picture lands on the Canvas as an asset of its own; asking again with the same name makes its next version. Use it later in a storyboard frame or a take, or drop it into a subject's frame to make it that subject's reference.
- **Realistic photos in one step.** Ask for a photo or a realistic picture and Claude right away shows a photo card (texture, place, camera, light, situation) with the price and the Run button, instead of a series of questions. Press Run if it fits, or say what to change ("from below", "night, with flash") and you get the new card and price. In a project with a Look, the camera style and light follow it unless you ask otherwise.
- **After a photo, Claude says briefly where it missed the card.** When a realistic photo lands, Claude compares it with its photo card and names only what came out differently, one short line each ("camera: asked for a side view, came out frontal"), or one line when everything matches. It suggests no fix and starts no run: tell it what to change.
- **A photo's card is kept with its prompt.** The photo card (texture, place, camera, light, situation) is now saved together with the prompt it was written for, and shown on the Prompt's card on the Canvas, under the text. Each version of the prompt keeps its own card, and Claude reads it from the project, so a long chat no longer loses it.
- **A sound with a long volume curve no longer fills the timeline card.** A track with more than six volume points (a tremolo, a fade drawn point by point) now shows one short line on the Canvas's timeline card: how many points, the range in dB and the seconds they span, such as "61 points, −12 to 0 dB, 0–6 s". Hover over the track to see every point. A track with a few points shows them as before.
- **Copying a card in View gives its ref again.** Select a card on the Canvas in View, press ⌘C and paste into the chat: its ref is there, as in Edit.
- **Copy a Prompt's text from the Canvas.** Right-click a Prompt (or a text file) and choose **Copy text** (or press T in the menu): its whole text is copied, ready to paste anywhere. **Copy ref** still copies only its name for the chat.
- **A sound playing on the Canvas now switches to the new version by itself.** Before, the old version went on playing until you reloaded the page.
- **Workflows that answer in text can run.** A ComfyUI workflow whose result is text, such as a summary written by Claude, Gemini or ChatGPT, is now priced, shown on a Run card and run like any other, and counts in your project's spend. Its answer lands on the Canvas as a Prompt you can read, edit, and use for the next generation.
- **Settings and Plugins are linked at the top of the projects page.** The link to your Comfy API key used to sit at the bottom, under all the projects; now **Settings** and **Plugins** are beside the page title.
- **Plugins keep what they download, and your plugins page shows how much.** A plugin that downloads something big once (a speech model, say) now keeps it in a place of its own that stays through updates, so it isn't fetched again. Its card on the plugins page says how much space that takes, and deleting the plugin deletes it too.
- **Plugins that need ffmpeg find the director's.** A plugin, or a tool inside it, that looks for ffmpeg by name now finds the one the director installed, so downloading only part of a video, for one, no longer fails with "ffmpeg is not installed".
- **The film's camera is decided up front.** Next to the Look, Claude now writes down how your film is shot: whether the camera stands still or moves, how it frames, and the pace. Every storyboard and take follows it, so shots feel like one film. Tell Claude to change it ("handheld", "slower", "more close-ups") like you would the Look.

## 0.2.0 — 2026-12-03

- **Check slides now come as a plugin with the program.** When you ask Claude to put a check on the Canvas, the slides are the same red cards in the same **Check** group beside the shot; your slides from before are kept, where you put them, and the Discarded panel lists them as before. Your plugins page lists "check" as coming with the program. Checks in the chat are unchanged.
- **The watermark on one video, posters and your DaVinci Resolve edits now come as a plugin with the program.** They work as before, free, and your plugins page lists them as coming with the program ("video-ops"). Two things differ: a watermark on a single video no longer takes your project's caption and colour by itself, so Claude gives them from the project unless you ask for others; and posters are made again each time you ask, in a new folder.
- **Music, upscaling and sound effects now come as plugins with the program.** They run as before, at the same price, and your plugins page lists them as coming with the program ("music" and "finishing"). A music track no longer has a usual workflow: Claude picks the one that fits, or asks you when more than one could, and the Run card names it.
- **A plugin's workflow can say what it makes, and bring its model's rules.** When a kind of generation (a music track, say) has no usual workflow, Claude is now shown the workflows of your trusted plugins that make it too, and can add one to your project. A trusted plugin may also bring the rules of the model it runs, so its runs are checked like the director's own, without the "rules not declared" warning; a plugin you haven't said yes to has no say over any check.
- **You can turn the content filter off for a project.** The director checks every take, frame and grid prompt for words the partner refuses after charging (real names, brands, violence, weapons, age words) and blocks the run. If a word is fine in your story, ask Claude to turn the filters off for that project: such a word becomes a warning on the Run card, naming it, and the run can go. The partner may still refuse the prompt and charge for it. Ask again to turn them back on.
- **Plugins can bring themes.** A plugin you trust may come with its own looks for the pages; ask Claude to list the themes and switch to one (they show as the plugin's name and the theme's). Adding a plugin never changes your look. If the plugin is updated and waits for your yes, or you remove it, the pages go back to the usual look until you say yes again.
- **A plugin can work on anything in your project.** Claude can hand a plugin a take, a storyboard frame, a panel of a grid, a rendered film or anything you named, not only your own files; a plugin's card made from a take says which take it is about and sits by its shot.
- **Paid plugin runs count in your project's spend.** A paid plugin run for a project now adds what it cost to the project's spend so far, as a line of its own ("plugins") in the header's breakdown: what the plugin says it spent, or its price when it doesn't say. A run that failed without saying is counted at its price and marked "failed, may have been charged". Runs from before this version aren't counted.
- **A video at another shape is taken, with a warning.** Adding a finished video as a take used to refuse one that isn't at your film's shape (a tall video in a wide film); now it is taken, and Claude tells you it may need fitting. A plugin's video can become a shot's take too: Claude runs the plugin for that shot, and each video it returns is the shot's next take, while a sound it returns stays a sound file for the timeline.
- **To assets.** A plugin's card that holds a picture, a video or a sound has **To assets** in its menu: the file becomes one of your project's assets, ready to use in a generation, and remembers which card it came from. Discarding the card later leaves the asset.
- **A plugin can leave its own cards on the Canvas.** A plugin may now put remarks next to your film, such as a note on a picture: each is a card drawn like a check slide, in a coloured header with its own name and i, grouped by kind beside the shot it is about (or the timeline, for the whole film). Rename, discard and restore them as any card; they are never used to make the film, and they travel with the project when you export it.
- **The Canvas opens in View: everything in order, nothing moves.** Every card sits where it belongs, whatever you dragged before: the script and your files on the left, the film's storyboard pages above the shots, one shot a row in story order, the timeline below. Press Edit at the top (or E) to move, group and arrange cards as before; your arrangement is kept and comes back in Edit. The separate project and shot pages are gone: their links, in older chats too, open the Canvas, a shot's on that shot. The film's storyboard pages and a track's volume points are on the Canvas now.
- **A slow answer is no longer reported as the director being off.** When a long piece of work outlasts Claude's wait, Claude is now told the director is still running and the work may finish, instead of being told to start it.
- **One yes to a paid plugin run starts it once, whatever happens.** Two runs asked for at the same moment on the same yes could both start; now only one does. A paid run that fails has used its yes too, so Claude prices it again and asks you before another try. Plugin and node commands now work through the running director, so a long plugin run finishes, and its files land in your project, even when Claude's command is cut off.

## 0.1.26 — 2026-12-02

- **Plugins.** A plugin adds something new to the director, such as a tool or ComfyUI nodes and workflows. Ours are in [reminiscor-director-contrib](https://github.com/reminiscor-vr/reminiscor-director-contrib), starting with the sampler: it turns your own sounds and a beat or MIDI file into music, no AI. Plugins run on your computer at your own risk, so each one waits until you tick Trusted on the new Plugins page (`/plugins`), and again after an update. Its settings and keys go there too, never into the chat, and paid runs still ask you first. Node packs Claude adds work the same way, and are refused if they would change ComfyUI itself. What a plugin makes from your project's files is drawn on the Canvas with lines from each of them, and its i says which plugin made it and how. A JSON, TOML or CSV file on the Canvas shows its text, laid out to read, instead of its file name. A plugin can also draw its own files on the Canvas: the sampler shows a score as a piano roll.
- **Your DaVinci Resolve edit, rebuilt with your takes.** Hand Claude an edit exported from Resolve as `.otio`: it lists the clips the edit uses, proposes a take for each, and rebuilds the edit with them, keeping each cut's timing, the tracks laid over each other, and the Transform and Cropping you set in Resolve. The film lands in the project as a new video.
- **A watermark on a single take.** Ask for the logo and the "made with AI" caption on one take, video or render, without assembling a final: it is drawn exactly as on a final, in the project's words and colour or others you name, and comes back as a new video in the project.
- **Posters.** Ask for stills from a take or a film, one every few seconds, at 1080 px on the short side, to pick a poster from.
- **A project opens on its Canvas.** Clicking a project in the projects list now takes you straight to its Canvas. The page view is still one click away: **Page view** at the top of the Canvas.

## 0.1.25 — 2026-12-01

- **A duplicated shot no longer runs away on the Canvas.** After `shot dup`, both shots show the same takes, and the Canvas got lost between the two copies: the first shot's frame kept growing to the right and the copy kept sliding away, until you closed the Canvas. Each shot's frame now shows the shared takes and grids as cards of its own, which you can move separately, and frames stay where you put them.
- **The Canvas's lines show which way they run.** Each line between two cards now carries a small arrowhead a short way out of the card it comes from, pointing to the card that was made from it or uses it: a Prompt to its takes, a frame to the take that used it, a reference to its subject, a take to its shot's output. The arrowhead keeps the same size and distance on screen however far you zoom.
- **See how a take or picture was made.** Everything the director generated (takes, storyboard frames and grids, sheets and plates) has an **i** in its header. Hover it to see the run: model and workflow, settings, cost, when, its id, and what it was made from with exact versions (a Prompt by name and version, with "now v5" if it has moved on since). Click it to keep that as a small window next to the card: select and copy from it, or press Copy; press an input to select its card. Open several to compare two takes.

## 0.1.24 — 2026-12-01

- **Linux: videos and sounds are taken again.** On Linux, adding an MP4, MOV or WAV to a project was refused as "not an image, video or audio file" whenever the machine had its own ffmpeg: the program kept that ffmpeg from starting. It now reads them as on Mac and Windows. And if ffmpeg itself cannot run, the director now says so, with ffmpeg's own reason (also in `app.log`), instead of blaming your file.

## 0.1.23 — 2026-12-01

- **The Canvas on your phone.** Open a project's Canvas on a phone or tablet, upright or on its side, to look through it while Claude works: one finger moves around, two fingers pinch to zoom, a tap selects a card (Claude sees what you picked), a double tap zooms to it (on empty canvas: shows everything), a long press opens the menu, and the button bottom left shows everything. Drag a card or a frame by its header to move it, by its corner to resize it. Tap a picture to open it full size; ▶ plays a take or a render full width, with sound. The menu now also arranges by links (the whole canvas, a shot, or the cards you picked), on the phone and on the computer. To reach it from the phone, put both on the same Tailscale network and run `tailscale serve --bg 8765` on the computer: the Canvas is then at your computer's Tailscale address, for your own devices only.

## 0.1.22 — 2026-12-01

- **One engine makes your films.** Renders now go through the same video engine as the rest of Reminiscor's video work, so a fix or a new effect there reaches your films too. Your films come out exactly as before: all 64 saved renders in 8 projects were checked and came out identical. Nothing changes in how you ask for a render.

## 0.1.21 — 2026-11-30

- **Design.** Ask Claude for another look of the pages ("darker", "gothic", "like a film noir") and the Canvas and the project pages change at once, for every project. "Back to the usual look" brings today's design back.
- **Ask Claude what's wrong.** Say "check continuity", "find the cringe" or "what's wrong in shot 3": Claude looks at what you named (a frame, a take, a shot or the whole film) for continuity breaks against the fixed facts and the subjects' descriptions, for slop (extra people, props that jump, hands, garbage text) and for story problems (repeats, stretches where nothing happens, sagging pace). It answers with slides: a still at the exact moment or panel, what is wrong there, which fact it breaks and how to fix it. They come in the chat; say "put it on the canvas" and they land as cards in a Check group beside the shot, which you discard like any card once fixed. The check costs nothing; each fix is priced on a Run card as usual.
- **Upscale a take to Full HD, and give it new sound.** Ask Claude to bring a 480p or 720p take up to 1080p (Pruna P-Video Upscale, 30 fps, about $0.03 per second): fur, grass and crops stay sharp. Or ask for new sound effects made from what the picture shows (Mirelo SFX 2.0, about $0.013 per second), to replace a take's synthetic sound: Claude lays the new track under the shot and mutes the shot's own. Both are paid runs and show their price on the Run card like every other.
- **Canvas: saving a render no longer leaves an empty file.** In the Claude app's browser, the save button's window let you pick a file but wrote nothing into it, so you got a 0-byte film, and saving over an earlier copy emptied that copy too. The button now opens the director's own Save window: pick Desktop, Downloads or another place, open folders or type a path, and press Save here. The app copies the film there, never over a file that is already there (it adds `_2`), and remembers the folder for next time. It works the same in any browser, on Mac, Windows and Linux.
- **Is a new render due?** The program now knows whether the film changed since the last render, down to what the shots play: a take added to a shot's output counts, even when the timeline itself stayed the same. The Canvas's timeline card says *changed since the last render* and what changed ("shot 1's output", "audio track music", "the title cards"), and Claude can tell you the same, or that a render would give the same film as r3. Rendering costs nothing, so Claude renders whenever you ask, and says when the film came out the same as an earlier one.
- **Canvas: find a card by name.** Press ⌘F (Ctrl+F) or / and type part of a card's name, key or ref (`dog_shake`, `take 4`, `s2-p1`): the cards found are outlined, with a count like 2 / 5. Enter takes you to the next one, selected and in view; Shift+Enter or ↑ goes back, or click one in the list. A card inside a collapsed frame shows its frame; a discarded one opens the Discarded panel on it. Esc closes the search and keeps what you selected.
- **Canvas: F frames the selection.** With cards or frames selected, F zooms to them; with nothing selected it fits everything, as before.
- **Canvas: arrange by links (Shift+L).** Each shot is laid out in order, top to bottom: storyboard, Prompts, takes, output, each take under the storyboard frame it was made from and each Prompt above the takes made from it, so the arrows are short and don't cross. A file or Prompt used in only one shot moves into that shot's frame; one used in several stays on the left, sorted by the first shot that uses it. A subject's references and your groups stay where they are. It arranges what you selected, or everything when nothing is. Only places change, never takes, and one ⌘Z puts it all back. L still arranges in a grid.
- **Claude shows you cards on the Canvas.** When Claude means a take, a Prompt or a shot, it selects it on your open Canvas and zooms to it, instead of describing where it is. Claude can also tidy or rearrange the Canvas for you; you undo that with ⌘Z too.
- **Links to any card.** A Canvas link ending in `#` and a card's ref (`…/canvas#asset:look`, `…/canvas#shot:2`) opens the Canvas on that card, selected and in view, as the render link already does for the timeline.

## 0.1.20 — 2026-11-30

- **Canvas: download a render where you choose.** The download button now sits on the timeline's player, top right, and saves the render picked below it: a Save window asks where (in browsers without one, it goes to your downloads). The name is now `video_vlada.1_German_Shepherd.cz.009.mp4`: project, shots, caption language and render number, joined by dots. The name says `480p` or `720p` only when the takes were made below 1080p (Claude marks that when it renders, `render --final --source-res 480p`): the film itself is always 1080p. Claude saves one into a folder with `project renders <p> r9 --save DIR`.
- **Name a take as you add it.** Adding a video you already have in the project, or another shot's take, as a take can now give the new take its name in the same step, like a rename (a name already used gets the next number).
- **Claude can read a video.** Claude makes a contact sheet, one picture of a video's frames in a grid with each frame's time, to see what your footage or a take shows before it cuts or prompts; it can look at a stretch more closely, or at each cut. It costs nothing and adds nothing to the project. An export now has a contact sheet beside each video, `contact-sheet.jpg`, so you can see a clip at a glance too.
- **Volume in the film.** Ask Claude for a shot quieter or louder, a part of a take quieter or silent ("no sound on the second half of take 4"), or the music down under a line: a shot's level goes on its timeline entry, a part's on the shot's output (it plays wherever the shot plays, easing over 0.15 s where the level changes), and the music's as points around the moment, sloping down and back up as in DaVinci. Claude asks before setting levels and says them back in plain words ("music down 15 dB from 0:13 to 0:16.5, over a second each way").
- **Claude can measure how loud a sound is** (`project loudness`): a render, a take or a music file, the average and peak of each stretch and the level second by second, to choose the levels from. It changes nothing.
- **Cut your own footage.** `project cut <p> <clip> 0:12.0-0:15.5` saves a stretch of a video as its own asset, fast and without re-encoding (several stretches at once, each its own asset). A clip still on your disk can be cut too: only the stretches you keep enter the project. The asset remembers where it was cut from, and Claude tells you when the cut had to start a moment earlier, at the clip's nearest keyframe.
- **A shot's output can use your clips directly.** `shot output` takes `asset:<clip>[0-4.0]` items: the clip becomes a take of the shot by itself, at no cost. `project shot cut <p> plan.json` builds whole shots from a plan of cuts, scene by scene, and checks the whole plan before changing anything.
- **Save a shot's output as one video.** `project shot bake <p> N` joins the output's pieces into one clean file (exact cuts, its sound, no watermark or captions), saved as a source you can feed into a generation, or keep as a take with `--take`.

## 0.1.19 — 2026-11-30

- **Canvas: save a render to the Desktop.** On the timeline card, pick a render and press ⤓ to Desktop: the film is copied there with a name that says what it is, like `video_vlada_1_German_Shepherd_cz_r9.mp4` (project, shots, caption language, render). A preview, twins, a resolution below 1080p or a ratio other than 16:9 are added to the name; a file already there is never overwritten. Claude can do the same with `project renders <p> r9 --desktop`.

## 0.1.18 — 2026-11-30

- **The film keeps its takes' frame rate.** The final (and the preview) was always 24 fps, so 30 fps takes lost every fifth frame and runs and pans stuttered. A render now plays at the rate of its clips (the rate that plays longest, when they differ). Set another for the project with `project fps <p> 25`, or for one render with `render --final --fps 30`; `renders` shows each render's rate.
- **Canvas: a video you add starts bigger.** A new video card was so narrow that the player's controls covered the clip and play was hard to press; it now starts half again as wide. Cards you already sized keep their size.

## 0.1.17 — 2026-11-30

- **Canvas: a shot's title no longer shows through a card lying on top of it.** When the timeline or another card outside any shot sat over a shot, the shot's title was drawn across its video; the card now covers it.

## 0.1.16 — 2026-11-29

- **Canvas: double-clicking the timeline's player opens the render you picked.** It used to open the newest render whatever was chosen under "renders". A render of one shot is now marked "shot N" in that list.

## 0.1.15 — 2026-11-29

- **Videos and sounds are recognised on a computer without its own ffmpeg.** Adding an .mp4 take, an .m4a or any other video or sound was refused as "not an image, video or audio file", because the director looked for ffmpeg elsewhere instead of the one setup installed. It now uses setup's own; if it is ever missing, the message says so. An .m4a is kept as an .m4a.
- On Windows, text with symbols such as → or in Cyrillic no longer breaks or garbles the director's replies.

## 0.1.14 — 2026-11-29

- **No git needed, on any system.** Setup now fetches the Higgsfield prompt skill the director's prompts lean on by itself, at the version it pins, so a computer without git no longer stops at "git is not recognized".
- **Setup works in Claude Desktop on Windows.** It failed while installing ComfyUI's Python packages, because Windows hides what Claude Desktop writes into AppData from everything else. A new install on Windows now goes to `reminiscor-director` in your user folder; an install that already works stays where it is.
- When setup fails it no longer blames the network or the disk by guessing: it points to the error above it, and the license reminder shows only after a setup that worked.

- The plugin installs on Windows again: the program's license moved out of the plugin's `bin` folder, which stopped the install there.

## 0.1.13 — 2026-11-29

- **A custom sheet prompt can be a prompt card.** Claude saves it as a prompt and the sheet runs that card's text, linked to it: the Run card names the prompt and version, and the Canvas draws an arrow from it to the sheet. Before, the sheet would have been sent the card's name instead of its text. A sheet run with its prompt written out in full is now linked to the prompt with that text, or saved as a new one; sheets already made that way are linked the next time the director starts.

## 0.1.12 — 2026-11-29

- The **Canvas**: a new view of a project, beside the project page (switch with *Canvas* / *Page view*). Everything in the project is a card on one surface you pan and zoom: the script and facts, subjects and assets, each shot as a frame with its storyboard, prompts, takes and output, and the timeline with all its renders. Move cards and they stay where you put them. Drag slowly to stretch a shot, yank a card to pull it out; group cards (G), collapse frames, colour them (C), arrange a messy area (L). Right-click or Tab opens a menu for what's under the mouse: put a take in a shot's output, use it in another shot, pick which version of a frame is shown, make an empty prompt for Claude to fill, discard and restore. Paste or drop pictures, videos, sound and text files straight onto it. Videos show a still until you press play.
- **Prompts are now kept as their own cards**, with versions. Ask Claude to change a prompt and it edits that prompt into its next version instead of pasting new text into the chat; the Run card names the prompt and version. Prompts of earlier runs are gathered once, one per distinct text in each shot.
- **Give anything a name** — a take, a frame, a grid, an asset, a prompt — on the Canvas or by asking Claude, then refer to it by that name. Select cards on the Canvas and tell Claude "these": it reads what you selected.
- **Remove a file or a prompt you added by mistake.** Press ⌫ on any card, including a picture you pasted or a prompt, and it goes to *Discarded*, from where you can bring it back. A file or prompt that nothing was made from can then be deleted for good there (*Delete forever*), or by asking Claude. Generated takes, frames and grids are only ever discarded, never deleted.
- **Undo and redo on the Canvas**: Cmd+Z takes back what you just did there (moving, resizing, arranging, grouping, colouring or collapsing cards, a discard, a rename, a change to a shot's output, a paste) and Cmd+Shift+Z does it again. Anything Claude or another window changed in the meantime is left as it is.
- **Canvas fixes and additions**: a video now plays on repeat until you stop it or play something else. Double-click a picture (or press Enter on a selected card) to see it full size, with its versions. A card made taller shows its text to the bottom. The script and fixed facts stand out in black. Arrows now also run from a prompt to the music track or sheet made from it, and from a music track to the timeline; something the timeline plays can't be discarded until it is taken off it. The *Discarded* panel has proper buttons (↶ to restore, a bin to delete for good), and says under a file why it can't be deleted. L on cards in several shots lines up those shots. Press ⌫ on a storyboard frame with no picture to remove it, and add an empty one from a shot's menu (*New storyboard frame here*). Cards no longer slide under their neighbours when Claude fills or adds them: the neighbours move out of the way. Double-click the project's name at the top to rename it.
- **Claude knows which project's Canvas you are on**, so "add this to the canvas" goes to that project; a file you hand over in the chat becomes its own card. Claude opens the Canvas and other pages in the side browser itself instead of sending links, and after a render shows the Canvas with the new film on the timeline card. A prompt Claude writes for a shot sits in that shot's frame right away, and Claude names prompts in the chat instead of pasting their whole text.
- **The Canvas says what to do next**: until the film's first render, the top line shows the project's next step (*Next: split the script into shots — ask Claude*), and each shot's frame its own until it has an output. Claude names the next step once at the end of each step. Say you don't want them, and Claude turns them off.
- **A subject is now a frame on the Canvas**, with its sheet (a place: its plate) and its references inside. Drop a picture's card into a subject's frame and it becomes that subject's reference, the same file, with no copy left behind; drag it out and it stays linked, with an arrow to the subject, until you choose *Unlink* in its menu. Mark one reference as the subject's main one (★, *Main reference* in its menu): Claude always uses it for that subject's sheet or plate. A picture linked to a subject can't be deleted for good until it is unlinked. Pictures of characters you added before show as their references. A subject's description is a readable card in its frame, and dragging the frame's corner makes the frame and its pictures bigger. A new subject shows as an empty frame right away, ready for a drop.
- **A subject's description is where its look lives.** Claude writes how a character, prop or place looks only in that subject's description and uses it word for word in every prompt for it, its sheet and plates included; the fixed facts keep the film's look, places, positions and rules, and point to the subjects. If the two disagree, Claude goes by the description and fixes the facts.
- **More Canvas fixes**: arrows from a prompt to the plate made from it show again; the *Discarded* panel's restore button is a curved back arrow, and under a file that can't be deleted it now says briefly what used it (*used in g54, g55*, *used in the timeline*). Undo in one window no longer moves a card another window moved since, and its message stays long enough to read.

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
