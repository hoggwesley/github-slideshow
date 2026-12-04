# Residual States game — handoff and decision log

Written at the end of the brainstorming chat so a fresh session can pick up without the chat history. Everything here was decided by the author unless marked OPEN.

Companion file: `residual-states-game-plan.md` (the v0.2 plan). **Parts of it are superseded**: everything about 3D/low-poly, the "UI decays to BIOS" idea, and the "Alphus auto-rescues you" fail-forward rule. Its systems (Tone, Clout/Leak/Humidity, Crowd Duel, Protagonist Profile, episode protagonist list) are still the working baseline.

## 1. What this is
- A game adapting **Canon Vol. 1** (10 episodes, 5 parts each; the author's satirical fiction about Moistnet, Graveslam, GULPZONE, Alphus Rokur, Scrunch Powders and the rest).
- **Free passion project.** Sideloaded APK, no store. No disclosure plans about AI use.
- **Baseline hardware: Retroid Pocket 6** (Snapdragon 8 Gen 2, 8GB RAM, 5.5" 120Hz AMOLED, active fan). The author plays on it daily.
- **Engine: Godot 4, 2D.** Landscape 16:9. Gamepad first, touchscreen where useful.
- Story, characters and worldbuilding matter most. Spectacle over mechanical depth. ADHD-friendly variety.

## 2. Core structure
- **Each episode is a level ("tape").** The player always returns to **Scrunch in a top-down hub**.
- Episodes arrive on Scrunch's device. Sometimes they play like watching a YouTube video where you must also play. Unlocks come through **fetch quests**, DMs and email about events.
- Each episode stars a different protagonist; Scrunch returns often (Eps 1, 3, 8, end of 10). Sometimes the player is Alphus.
- Genre-hopping across the whole game: top-down (3/4 oblique is the proposal, see OPEN), side-scroll (including vertical sections), beat-em-up, shmup (Gradius-style), old-school racing (Runchard's bike), rhythm, cue/triage queues, wiring puzzles.
- **Design language: take a known genre and invert one rule based on the character's neurosis.** About 8 reusable genre templates, reskinned many times.
- Anchor gags (the author's own ideas): Runchard top-down in a crowd, his targeting locks onto boots like a tractor beam, you mash to break the pull. Marvin side-scroll escort keeping Runchard from boots. A Gradius-style segment as Runchard's crotch where the hazards (boots) are what you must get hit by.
- Canon episode endings are locked ("canon is the rails"). Choices change *how*, never *what*.

## 3. Difficulty rules
- Timed/coordination minigames are **short**. **No auto-pass.** Bad performance means **bad payouts**, never a blocked path.
- Some stretches are long and narrative. Some are real challenge: hard bosses and a little platforming stress are fine, but not the default. Not a hard metroidvania.
- Optional challenge content can live in its own arcade app with its own rewards.

## 4. The device is the RPG
- Scrunch starts with a **limited T9 phone**. **All text input is T9** until you upgrade.
- **Snake and Brick Breaker are always available** (Brick Breaker with the BlackBerry-type phone).
- Upgrade ladder is all vintage: Kyocera, BlackBerry-type, an old smartphone (UI fully recreated), old CRT Apples. Bandwidth is a stat; loading screens are minigames.
- Hub locations: **motel room (has a computer)**, **public library** (ghost town, basically a homeless shelter because almost no one can read), GULPZONE (save point and shop).
- Pixel art appears only where it is diegetic: Nokia-style phone screens, Snake, old-OS icons.

## 5. Moistnet, ads, email, currency
- **The Moistnet gets as much design thought as everything else** ("people live online"). The author wants to rebuild the internet as part of this and is sitting on ideas. Parking lot: browsable pages vs a feed, which apps matter, the healthiest-state look.
- Feed states: always-on ticker, an open overlay that slows the world, and a locked state the game can take away (Crankeen's side has none, Terence's turns to test patterns, Ep 10 deletes apps).
- **TONS of ads**, as spectacle: pop-ups with fake X buttons, skippable pre-rolls where "skip in 5" is a survival minigame, banners that give junk currency, ads targeted at what you just did. They live in hubs/Feed/transitions, **not inside timed sections**.
- **Email is a sophisticated system**: quests, spam, chain letters, mom forwards, unsubscribe mazes, attachments that are minigames, Reply All as a weapon, quota upgrades.
- **Local AI replies to some emails in the background.** Candidate: the NobodyWho Godot plugin (llama.cpp, lists Android support). Needs an **uncensored** small GGUF model (author has used local models on phones). Check license for redistribution (Apache/MIT easiest) and run `llama-bench` on the Pocket 6 before committing (estimate only: high single digits to 20+ tokens/s for a 1B-class Q4 model). Run it in the hub/idle, not mid-minigame, with template fallback. Story-critical mail is hand-written; NPC reactions are rule-based.
- **The assistant must NOT be named Jeeves.** Jeeves is a late reveal and crucial to Ep 10. Idea (the author may veto): the assistant is a nameless Smart Reply/Help feature that is revealed as Jeeves in Ep 10.
- **Currency is intentionally bloated**: about 3 usable (one does almost everything, two matter), several junk currencies that collect and cash in later for a useful one (exchange rates can float with Humidity/Alphus's forecast), and a couple that buy exactly one item in the whole game (achievement-like).

## 6. Art direction
- **Not pixel art** (except the diegetic device screens). **Not obviously cutout.** The author wants an **early-2000s** look.
- Leaning **Homestar Runner / Flash-cartoon**: bold outlines, flat color with gradient shading, glossy Y2K UI (aqua bevels, chrome, XP window frames). Add **Jet Set Radio flavor in code**: halftone overlay, outline pass, speed lines, graffiti-spray transitions, screen shake.
- **Character pipeline (leaning):** the hand-drawn-parts-at-every-angle approach is too slow. Preferred: **Blender "sprite factory"**: build each character once as a chunky 3D model, share one rig with swappable heads and outfits, render all angles and animations with a flat toon material and thick outline at about 12 fps, output sprite sheets to Godot. **The author designs the characters and paints faces/expressions/textures**; big dialogue portraits stay fully hand-drawn. The author has **Blender and Pixellab MCP servers on their own machine** (not available in the cloud session).
- A Gemini-made mockup of Scrunch exists (three views: slumped with a churro wrapper, front shaky, overhead): curly brown hair, orange/black striped tee, gray baggy pants, dark circles, bloodshot eyes. The author would draw it differently; it is only a reference.
- **Worlds:** one kit per location type, reused with hue shifts. Hubs and interiors are single painted screens. Side-scroll uses 3-4 parallax layers. Signage is the cheap worldbuilding (about 20 sign gags per location in the canon's voice). Humidity effects are shaders. Grey-box every level in flat colored rectangles before painting.

## 7. Systems carried over from plan v0.2
- **Tone system**: four tones (Leak, Deflect, Perform, Flag) in a counter cycle, mapped to the four face buttons in social contexts.
- **Meters**: Clout, Leak, Humidity. Alphus acts as the game's director and climax trigger.
- **Crowd Duel (Graveslam)**: booked finishes ("kayfabe"), scored by star rating instead of win/lose. Reskins into the Feel-Off, Debate and moderation duels.
- **Protagonist Profile**: each protagonist is a data resource with their own rule.
- Episode protagonists and signature mechanics: see the table in plan v0.2 (Scrunch, Runchard, Scrunch, Shaylee, Terence, Alphus, Angelica, Scrunch, Lexxi then Runchard, Daryl then Scrunch).

## 8. OPEN questions
1. Top-down angle: 3/4 oblique (shows boots and building fronts) or overhead? Recommended 3/4 oblique; the author has not confirmed.
2. Episode 6 protagonist: Alphus or Crankeen.
3. Episode 8 gameplay approach is undecided.
4. Final character pipeline: confirm the Blender sprite-factory route with a style test on Scrunch.
5. Jeeves/assistant reveal idea: accept or veto.
6. Voiced narration or text-only?

## 9. Suggested next steps
1. Put the game in its **own repo**; move `CLAUDE.md` to its root and the canon stories into `canon/`.
2. **Style test**: Scrunch in the Blender toon pipeline vs hand-drawn, viewed on the Pocket 6.
3. **"Boots test" prototype in Godot**: the three Runchard gags (tractor-beam top-down, Marvin escort, inverted crotch shmup) with rectangles, running on the Pocket 6. Proves the "genre hopping is fun" thesis.
4. Run `llama-bench` on the Pocket 6; shortlist uncensored models and check licenses.
5. Prototype T9 input on the handheld.
6. Then write **plan v0.3**: a part-by-part map of all 50 beats to genre templates.
