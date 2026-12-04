# Residual States: Canon Vol. 1 — Game Mechanics Plan (v0.1)

Third-person, retro low-poly (PS1/Doom-era look), story-first RPG for Android handhelds (Retroid / AYN). Free passion project. Ten episodes, one protagonist each, returning to Scrunch often.

I read all ten episodes start to finish before writing this. Everything below is built from what is on the page.

---

## 0. Design pillars

1. **Canon is the rails.** The episodes end the way they end. Runchard loses to The Stomper and keeps denying it. Terence goes extinct. The shooting can't be stopped. Player choices change *how* a scene plays, never *what* happens. This is what lets us tell every episode "as it is."
2. **Characterization as controls.** Each protagonist plays by a rule that is their personality. Runchard's camera is pulled toward boots. Lexxi can't be staggered. Shaylee's buttons are reactions she's been trained to give. One codebase, ten rule sets.
3. **One input grammar.** Four face buttons are four *tones*. Dialogue, duels and minigames all use them.
4. **Reuse everything.** A handful of environment kits, one modular body, five systems, four minigame templates. The setting does this for us: a dead mall, a motel, a GULPZONE and an arena show up in nearly every episode.
5. **The whole story is always shippable.** Every episode exists first as a cheap "Tape" (VHS-collage stills plus narration plus Feed text), then gets upgraded to 3D, then gets its playable mechanics. If you stall at episode 6, episodes 7-10 still exist.
6. **Handheld first.** Short parts (5-10 min), autosave on suspend, big readable text, 16:9 and 4:3 safe UI.

---

## 1. Platform and tech

- **Engine:** Godot 4 (free, strong 2D/3D, GDScript is Python-like). Compatibility renderer for the widest device support; the Mobile (Vulkan) renderer if testing shows headroom.
- **Look:** render internally at about 640×360 and upscale. That is the authentic PS1 look, it is cheap on the GPU, and it saves battery. Shaders: vertex snapping, affine-ish texture warp, dithering, VHS tracking glitch as the scene-transition effect.
- **Hardware:** the Retroid Pocket 6 and AYN Odin 2 Portal are reported to use Snapdragon 8 Gen 2 (spec sites conflict, so verify on the official pages). That is far more than a PS1-style game needs. **Target the weakest device you actually own.**
- **Input:** handhelds expose built-in controls as an Android gamepad. Verify on a real device in week one, before anything else is built on top of it.
- **Distribution:** sideloaded APK. No store review to design around.

### Controls (remappable)

| Context | A | B | X | Y | Sticks | Triggers |
|---|---|---|---|---|---|---|
| Explore | Interact/talk | Sprint | Use snack | Open Feed | L move, R camera | R lock-on |
| Social (dialogue, duels, minigames) | Leak | Deflect | Perform | Flag | L move | L guard, R lock-on |

---

## 2. Frame structure

- **The Motel Hub.** Scrunch's motel room is the main menu. The TV and VHS player is the episode select; each episode is a tape. The room also holds the Leak Log (codex) and gallery.
- **Episodes → Parts.** Ten episodes, five parts each, matching the canon's own structure. 50 beats total.
- **Scrunch interludes.** Between non-Scrunch episodes, a short Scrunch scene in the motel keeps him present. Scrunch leads Episodes 1, 3, 8 and the final scene of 10.
- **The diegetic UI arc.** The HUD is a glossy Moistnet skin in Episode 1, goes corporate by 5, starts melting in 10, and is gone entirely for the last scene.

---

## 3. Shared systems

### 3.1 Movement, camera, interaction
Standard third-person: left stick move, right stick camera, lock-on. **Hybrid camera:** free camera outdoors, **fixed cinematic angles** in interiors (PS1 survival-horror style). Fixed angles cut the art bill (model only what the camera sees) and give comedy framing control. Vehicles (Runchard's bike, Denial) are simple low-poly rigid bodies.

### 3.2 Tone system (the core)
Four tones, one per face button:

| Tone | Meaning | In the canon |
|---|---|---|
| **Leak** | sincere, vulnerable | Scrunch's final post; Shaylee's sermon |
| **Deflect** | irony, numbness | Fenty, Lexxi, Runchard |
| **Perform** | brand, clout, monetize | Tad, Tank, Mimicus |
| **Flag** | call-out, aggression | Piss Morgin, Dusty, Jaxxon |

They form a cycle: **Leak** pierces **Perform**, **Perform** co-opts **Flag**, **Flag** exposes **Deflect**, **Deflect** numbs **Leak**. Fenty beating Terence in Episode 5 and Mimicus beating Scrunch in Episode 1 fall out of this for free.

- **Dialogue:** every reply is tagged with a tone. NPCs have tone resistances. Replies change relationships, meters and flavor lines, never canon outcomes.
- **Duels:** tones are attack stances (see 3.4).
- **Minigames:** targets demand tones (see 3.9).

### 3.3 Meters
- **Clout:** external. Gained from Perform and Flag. Powers crowd swings in duels.
- **Leak:** internal. Gained from Leak. Spent on a **Leak Burst**, an emotional discharge that glitches nearby tech, stuns, and triggers story beats.
- **Humidity:** world-level (see 3.5).
- **Coin:** currency (the canon has SlamCoin, CryCoin, Moistcoin; the game collapses them into one). Used at GULPZONE.

There is no letter grade or morality score. At the end of each part the Feed shows **Tags Earned**, auto-generated labels in the canon's voice ("Survivor," "Hero," "Potential Podcast Host," "ZOBLO Adjacent"). Tags unlock Leak Log entries and give replay value with no branching cost.

### 3.4 The Crowd Duel (Graveslam)
This is the confrontation engine, and it carries the most weight in the plan.

- **Kayfabe.** Graveslam is pro wrestling, and pro wrestling has scripted finishes. So matches are **booked**: the finish is fixed by canon. Your job is to *work the crowd*. The score is a **star rating** for the match, not win/lose. This reconciles "canon outcomes" with real player skill, and it is true to the source.
- **The crowd is the health bar.** One tug-of-war meter. Both fighters push it.
- **Moves:** the four tone buttons. Leak = heavy emotional slam. Perform = flashy combo that builds Clout. Flag = quick strike. Deflect = counter/guard. Use the cycle in 3.2 for counters.
- **Spots:** the script marks beats ("Runchard falls at the Stomper's feet"). Hitting spots on time raises the rating.
- **Reskins:** the same engine runs the Episode 1 Tribunal, the Episode 5 Feel-Off (rounds against Fenty), the Episode 6 Debate, and the Episode 10 moderation duel. The ring is one skin among several.
- **MVP:** 1v1, lock-on, four tones, crowd meter, scripted finish. Tag-team (Episode 2's 2v1) comes later.

### 3.5 Humidity and Alphus (the game's director)
Each scene has a Humidity value that rises with crowd frenzy, brand intrusion and sincerity breaking through. Visuals: fog density, dripping UI, melting props. Effects: twitchier NPCs, glitching physics. At thresholds the Feed ticker issues **Forecast Warnings**. At 100, **an Alphus Event** fires: a scripted deus-ex-machina climax that advances the story to the next canon beat.

Alphus appears at the climax of Episodes 1, 2, 4, 6, 8 and 10 in the canon, so this is faithful structure. It doubles as **fail-forward**: if you fail a section repeatedly, Humidity spikes and Alphus intervenes. There is no game-over screen. Failure is another route to the next beat, played for laughs.

### 3.6 GULPZONE and the Motel (safe rooms)
Every episode has a GULPZONE (a gas-station convenience store). It is the **save point and shop**: taquitos (heal), slushies (buff), churros, chalupas, funyuns. The bathroom mirror is where Alphus gives hints. Inside an episode it plays the role the typewriter room plays in a survival-horror game.

### 3.7 The Feed and the Leak Log
A persistent ticker and pop-up comment layer, fed directly from canon text: headlines, jingles, press releases, FAQs, apology letters. The **Leak Log** collects them. This is a high-value, low-cost way to deliver the voice, since the canon already reads like UI copy.

### 3.8 Protagonist Profile (the rule module)
A data resource per playable character, in Godot terms: movement params, which tones are available, camera style, HUD skin, and one **signature verb**. Everything else is shared. Adding a character should be a data job plus one small script.

### 3.9 Minigame templates (build once, reuse)
1. **Cue Queue:** items scroll in, hit the right tone before the timer. (Episode 4 forgiveness throne, Episode 10 moderation, Episode 1 posting.)
2. **Leak Curve:** hold/shape the stick along a waveform while a beat plays. (Episode 3 vocals, Episode 5 takes, Episode 2 suppression.)
3. **Evade:** avoid sight cones of drones and streamers. (Episode 8, bits of Episodes 1 and 3.)
4. **Fix-It:** connect cable ends in a node puzzle. (Episode 10.)

---

## 4. Episode-by-episode

Scope: **S** = mostly Tape + one set-piece, **M** = half playable, **L** = fully playable.

| Ep | Protagonist | Signature mechanic | Canon end (locked) | Scope |
|---|---|---|---|---|
| 1 | Scrunch | **Drift** + Cue Queue + first Crowd Duel | Scrunch becomes "emotionally ambient," posts the sincere photo | L |
| 2 | Runchard | **Suppress** meter + bike | "I enjoy the pain" confession, Bottom Commander patch | M |
| 3 | Scrunch | **Leak Curve** singing + stage-fright camera | "Fuck you, Rauno," disqualified, apology letter | M |
| 4 | Shaylee | **Reaction Throne** (Cue Queue) with remapping buttons | "I was the proof. He was the ad." Rustler flushes | M |
| 5 | Terence | **Takes** that burn out his tone buttons | The Emotionally Extinct Man | M |
| 6 | Alphus (alt: Crankeen) | **Forecast**: build and release pressure fronts | Crankeen's cigarette, the Luddening rises | M |
| 7 | Angelica (+Barb vignette) | **Script vs. Break** teleprompter | RALF statue, Angelica's hijack, the leak loops | S |
| 8 | Scrunch | **Hide**; Evade; unwinnable press conference | Monetized afterleak; Scrunch just chews | S |
| 9 | Lexxi, then Runchard | **Numb** duel; **Boot Gravity** camera | Runchard's denial continues; Lexxi signs | L |
| 10 | Daryl (+Downmodder, Scrunch) | **Fix-It** wiring; moderation duel; the fumble | Moistnet logs off; Scrunch feeds the Tamagotchi | M |

### Episode 1 — The Traumacore Initiative (Scrunch)
- **Rule:** Scrunch is passive, so *the world drags him*. Crowds and events push him along a path and you steer within it. He starts with only Perform and Deflect.
- **P1 (motel):** tutorial. Tad and Krunk drop through the vent. P2: **Cue Queue** posting fake trauma while Mimicus Maximus learns. P3: the **Tribunal**, first Crowd Duel against Mimicus. Scripted loss.
- **P4:** the crash. Humidity maxes, servers melt, escape across collapsing feed panels. Alphus Event.
- **P5:** Scrunch returns as @RealScrunch420. He can only do Leak. The last beat is assembling the final post (cracked TV, Chalupa, Garfield shirt). The game withholds Perform and Flag; the mechanics carry the theme.

### Episode 2 — The Ballad of Runchard
- **Rule:** *Suppress.* Hold a trigger to hide every reaction; it grants armor and fills **Pressure**. At full Pressure he breaks.
- **P1-P2:** ride Denial through the rally; the Bisquick concert is a Leak Curve where you must *not* react to the beat. P3: Rhonda's rant is a crowd-heckle scene; Alphus arrives (Barbra Streisand lightning). P4: the 2v1 slam; the confession is the first allowed Leak Burst. P5: the patch.

### Episode 3 — Moistvision (Scrunch)
- **Rule:** *Stage fright.* The camera counts faces in view; more than six raises a nosebleed meter, so you steer the camera away from the crowd.
- **P2:** Altitud's training is the Leak Curve ("mean less, then more"). P3: Rauno's performance plays backstage; Scrunch's panic is an Evade. P4: the performance; the game forces the "FUCK YOU, RAUNO" button prompt that you are trying not to hit. P5: **the apology letter** is a typing minigame with Scrunch's misspellings. That letter is already a perfect interaction.

### Episode 4 — The Leak of Faith (Shaylee)
- **Rule:** *Compliance.* She reacts to confession streams with three buttons (thumbs, heart, tear-smile) while an **Engagement Patch** battery drains. Mistakes make the UI glitch.
- **P4:** the buttons remap and scramble, then a **Speak** prompt appears: hold to say the truth. She vanishes. **P5 is a Tape** from the viewer's seat, where only the Like button works. Whatever you press, you like it.

### Episode 5 — Bradleyshaw (Terence)
- **Rule:** *Takes.* The director calls "Emotion reset in 3, 2, 1" and you hit emotional cues. **Each take permanently disables a tone button.** By P5 he has none.
- **P1:** the contract, with fine print that scrolls too fast to read. P2: the 10-10-220 shoot. P4: the **Feel-Off**, a Crowd Duel against Fenty, whose Deflect literally puts the crowd to sleep. P5: the kid in GULPZONE. No tone buttons, just A to answer. "Did it work?" "No. But it paid well."

### Episode 6 — The Cringe That Leaked a Nation (Alphus)
- **Rule:** *Forecast.* Build **Pressure** by absorbing the Admin's cringe posts, then release it as gusts and rain that wreck his PACEME harvester and Love Contract tents.
- **P4 (the debate):** you referee a three-candidate Crowd Duel. Keep the **Shames Per Second** under 9.8 until it spikes and the blackout lands. P5: a two-minute handoff to **Crankeen** (a smoke-break walk) that sets up Episode 10.
- *Alternative:* play Crankeen from the start. Alphus is more fun to play; Crankeen is more grounded. Your call.

### Episode 7 — The RALF Reboot (Angelica, with a Barb vignette)
- **Rule:** *Script vs. Break.* On a three-camera sitcom set (a perfect use of fixed cameras), teleprompter lines scroll. You say them, and each one raises a **Break** meter. At the top, you hijack the broadcast.
- **Barb vignette:** a short yard-sale Cue Queue showing how the casserole empire accidentally starts. It is a satire target, so it stays a vignette.

### Episode 8 — Forecast: Redacted (Scrunch) — handle with care
- **The rule I'd hold:** the player never controls violence, and violence stays off-screen (sound, a destroyed Smartboard, a feed overlay). The satire's target is the monetization of the tragedy, and the mechanics should aim there.
- **P2 (the Explainer):** a non-interactive Moistnet documentary. I would *not* build a radicalization sim. The only interaction is a Skip button the game refuses ("Unskippable: sponsored").
- **P3:** Scrunch hides in the janitor's closet (Evade from livestream drones). P4: the press conference, a Crowd Duel you cannot win; Scrunch only gets Deflect. P5: the **Afterleak Economy** marketplace where your pain becomes merch and you can only Decline. Plus the tribute match. This is the episode where I'd want your call before any building.

### Episode 9 — Heel vs. Heel (Lexxi, then Runchard)
- **Lexxi, P3:** *Numb.* She never staggers. Meemaw Slapgut's hits raise the crowd *against* Meemaw. You win with one well-timed retail punch.
- **Runchard, P4:** *Boot Gravity.* The camera is pulled toward The Stomper's boots; you hold the right stick to force the eyes up and mostly fail, and the crowd loves it. **P5:** all four tone buttons become **DENY**. It pays off Episode 2's Suppress and is the best joke in the plan.

### Episode 10 — 404 Prayers (Daryl, then Scrunch)
- **Daryl** ("Fucking Daryl") is the right protagonist. He is well-meaning tech support nobody wants, and he's the one who accidentally deploys `logoff_all.exe`.
- **P1:** wire the Luddening's mesh network (Fix-It) while getting pelted. P2: **Downmodder vs. Thunderboy** as a moderation duel where his 17 laminated rules are the moves. P3: Jeeves, a Q&A puzzle with the Speak & Spell. P4: you carefully route a cable and *the game makes you trip*. The fumble is the player's last act.
- **P5:** control returns to **Scrunch**. The HUD is gone. He feeds the Tamagotchi a memory. The final beat is the ringing payphone.

---

## 5. Cross-episode arcs

- **Scrunch's controller is a character:** drafted with two tones (1) → uncontrolled Leak (3) → Deflect only (8) → no buttons at all (10).
- **Moistnet decays on screen:** the HUD skin degrades across the whole game.
- **GULPZONE persists:** from thriving store to abandoned, with Lexxi working it in Episode 9.
- **Alphus:** the game's director, always arriving at the climax.

---

## 6. Scope tiers and build order

**Tiers per episode:**
- **Tier 0, Tape:** VHS-collage stills, narration, Feed UI. Cheapest. The full story can exist at this tier.
- **Tier 1:** 3D cutscenes in the low-poly kit.
- **Tier 2:** playable mechanics.

**Asset strategy (this is what makes it possible):**
- **One modular humanoid base** with swappable heads and outfits and a shared skeleton. About 40 named characters can come out of it. Mascots (Fenty, RALF) are costumes over the base.
- **Five environment kits:** dead retail/mall, motel/strip-mall exterior, arena/stage, school/institutional, outdoors (fields, culvert, road).

**Phases:**
0. **Foundations (do first):** Godot project, retro shader pipeline, one APK running with gamepad on a real device, modular body, Tone-tagged dialogue, Feed UI, autosave.
1. **Vertical slice: Episode 1, Parts 1-3.** Motel → Mimicus → Tribunal. It proves movement, Tone dialogue, Cue Queue, Crowd Duel, GULPZONE, and one Alphus Event. If this isn't fun on the device, stop and fix before building more.
2. **Harden the Duel:** Episodes 2 and 9 (both Runchard, with the Suppress/Boot Gravity pair).
3. **Fill outward** in canon order: 3, 4, 5, 6, 7, 8, 10. Tape first, then upgrade.

**Honest scale:** this is multi-year, part-time work at full 3D for all ten. The tiering is there so the story is complete early and quality accrues over time. The first vertical slice is a few months of evenings, as a rough guess.

---

## 7. Open decisions

1. **Episode 6 protagonist:** Alphus (more fun) or Crankeen (more grounded)?
2. **Kayfabe and star ratings:** instead of win/lose in duels. I strongly recommend it, but it's your game.
3. **Episode 8:** the handling above, or something different? Needs your decision before building.
4. **Baseline device:** which Retroid/AYN do you own? That sets the performance budget.
5. **Narration:** text-only VHS subtitles, or will any of it be voiced?
6. **Art pipeline:** you model; do you want me writing Blender scripts for blockout geometry (walls, shelves, set pieces), with characters done by hand?

---

## 8. If we drop low-poly 3D (v0.2)

Nothing in sections 3-5 depends on how the game is drawn. Tone, the Crowd Duel, Humidity, Protagonist Profiles and the minigames are all logic. Only the art pipeline changes.

| Option | Third-person feel? | Who makes the art | Cost | Verdict |
|---|---|---|---|---|
| **A. Drawn sprites / paper cutouts standing in simple 3D rooms** (Doom, Paper Mario, Octopath) | Yes: camera behind and above, can orbit | You draw characters; rooms are basic boxes with painted textures | Low-medium | **My pick** |
| **B. Painted fixed-angle scenes you walk around in** (point-and-click, Resident Evil backdrops) | Yes, but the camera is fixed | You paint each scene | Low per scene, adds up | Great for interiors; pairs with A |
| **C. Painted isometric** (Disco Elysium) | Reads as top-down-ish | You paint | Medium | Best for dialogue-heavy RPG; risks the feel you dislike |
| **D. First-person sprites** (Doom proper) | No | You draw NPCs only | Lowest 3D | Cheapest, but breaks your third-person preference |
| **E. The Feed is the game** (Hypnospace Outlaw style) | N/A | UI and text | Lowest | Most original fit for this world; see section 9 |
| **F. Your hybrid: top-down levels plus vertical side-scroll** | No | You draw | Medium | Works, but it builds the two modes you said you rarely enjoy |

**Why A.** Doom's own enemies are flat sprites in 3D rooms. You get depth, a movable camera and a third-person view without modeling, rigging or 3D animation. The South Park: Stick of Truth look you like is cutout animation: a few body parts moved with simple tweens. One base cutout skeleton with swappable heads and outfits covers about 40 characters. Mascots are costumes over the base.

**On your hybrid (F).** Two keepers from it. First, **vertical sections as set-pieces**, not as the main mode: the Episode 1 crash escape and the Episode 10 collapse are natural "falling through the Moistnet" descents. Second, an **overworld as a map screen**, not a walkable top-down map. Moving "level to level" through a Moistnet map app is cheap and fits the world.

---

## 9. The Moistnet layer (v0.2)

Your instinct is right: this deserves as much design as the rest. My proposal is that the game has **two layers**, the **World** (rooms, people, duels) and the **Feed** (the Moistnet), and the Feed is half the game, not a menu.

### 9.1 Three states
- **Glance:** an always-on ticker and notification badge. Canon headlines, comments, tags scrolling.
- **Open:** one button (Select or Y, remappable) opens the full Feed as an overlay. The world slows but does not stop, so scrolling has a cost. That is the "people live online" idea made into a mechanic.
- **Locked:** the game can take it away. Crankeen's Luddening has no Feed. Terence's turns to test patterns. In Episode 10 the apps vanish one by one. The final Scrunch scene has none.

### 9.2 What it does mechanically
- **Your profile is your character sheet.** Followers are Clout, authenticity is Leak, Tags Earned are your titles.
- **The inbox is the quest log.** Quests arrive as DMs, summons, tags and group chats.
- **DMs and group chats carry relationships** and overflow dialogue (Tad and Krunk spamming Scrunch).
- **Chat is the crowd.** In duels and livestreams the comment stream is the live feedback on your tone choices. The crowd meter is the chat.
- **The map is a check-in app.** Travel between levels there.
- **Storefronts are the shop.** GushHub, Forgivr, MANIFEST MEN, the GULPZONE loyalty app (coupons from the canon).
- **Search and investigation puzzles.** Hypnospace-style: find the page, find the clue.
- **The world reacts in real time.** Everything you do spawns posts, ratios and tags that appear in the Feed.

### 9.3 Every protagonist has a different device
This slots straight into the Protagonist Profile (3.8): Scrunch gets alerts in his frontal lobe, Shaylee has the GushHub tablet, Runchard has his MoistPrivate browsing history (the boot catalogs), Lexxi has the GULPZONE register and her vape, Alphus *is* the weather app, Daryl has cables and Jeeves, Crankeen has a Nokia brick and a mailing list.

### 9.4 The skin decays
Glossy modern slop in Episode 1, corporate in 5, then Web 1.0 gray, then BIOS, then nothing. It is a theme swap, so it is cheap, and it matches the canon ("the rain turned into BIOS").

### 9.5 The app suite
Your other files already supply parody brands to reuse: Moistnet itself, Sphinctergram, Taintbook, Gulpmail, Dinsey Plus, plus Canon Vol. 1's GushHub, Forgivr, Moistnet Live and the Graveslam betting feed. Start with 6-8 apps and one consistent UI language.

### 9.6 Offline, always
No live AI or network at runtime. Everything is pre-written text and templates, with reactive posts assembled from canon-voice fragments. That keeps it free, fast and handheld-friendly.

### 9.7 Input
Many Retroid and AYN models have touchscreens (verify yours). Support both **touch** and a **stick cursor**.

### 9.8 Build the Moistnet first
This is my strategic suggestion. The Feed is mostly UI and text, which is cheap, and text is what you have a lot of. It is also the most original piece. A playable Moistnet that runs Episode 1 as a Hypnospace-style experience, with a thin world layer, is a better first prototype than a 3D room.

### Parking lot
Your own ideas about rebuilding the internet go here when you're ready. Questions waiting for you: how much is browsable pages versus a feed, what the Moistnet's look is at its healthiest, and which apps matter most.
