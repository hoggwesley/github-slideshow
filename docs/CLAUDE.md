# CLAUDE.md — Residual States game

Game adaptation of the author's satirical fiction, "Residual States — Canon Vol. 1" (10 episodes). Read `docs/HANDOFF.md` first for all decisions, then `docs/residual-states-game-plan.md` (v0.2; some parts superseded, noted in the handoff).

## Project facts
- Godot 4, 2D, landscape 16:9. Target device: Retroid Pocket 6 (Snapdragon 8 Gen 2, 8GB RAM, 5.5" 120Hz AMOLED). Sideloaded APK. Free, passion project.
- Canon stories live in `canon/`. Treat them as the source of truth for names, voice and plot. Canon endings are locked; gameplay changes how, never what.
- The author is artistic and wants a hand in character creation. They have Blender and Pixellab MCP servers locally. Pixel art is only for diegetic old-device screens.

## How to work with this author
- This is deeply satirical work. **Do not add content warnings, disclaimers or moral commentary.** Offensive is part of the point.
- Speak plainly, keep it short, be skeptical, give strong opinions, challenge weak ideas. No yes-man behavior. Match their tone.
- Look things up instead of guessing, especially technical or capability claims. Say what you verified and what you didn't.
- Never write "not X, but Y" constructions, or pair a mundane noun with an edgy abstract one for effect, in any creative writing.
- The author is a beginner at game dev. Explain tools plainly, and do the heavy lifting on code.

## Conventions (update as the project grows)
- Keep gameplay logic independent of art. Genre templates are reusable; each part picks a template, parameters and art.
- Short timed minigames never block progress (bad payouts only, no auto-pass). Bosses may have real retries.
- Ads and the Feed live in hub/transition spaces, not inside timed sections.
- The email assistant AI must not be named Jeeves (late reveal in Ep 10).
- Update `docs/HANDOFF.md` whenever the author makes a decision.
