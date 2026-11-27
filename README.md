# Bomb Survival

![Gameplay screenshot](docs/hero.png)

A solo first-person survival game in Unity (C#). Dodge 12 types of bombs and 6 random events as the difficulty climbs from calm to chaos.

**[Download for Windows (Google Drive)](https://drive.google.com/file/d/1WN5VfoZ7mQJcF-ApM11ZgvpE_M-qpVj5/view?usp=sharing)**
If Drive says it can't scan the file for viruses, choose "Download anyway", then unzip and run the .exe.

## What it is
- Survive 150-second rounds while a director scales the difficulty continuously, with 6 named tiers from Low to Crash.
- 12 bomb types (including flashbang, EMP, nuke and giga bombs), 6 random events (meteors, missile rain, lava rise and more), and 3 game modes (Classic, Cursed, Low Gravity).
- Stackable status effects (15 types), plus skills and perks you unlock as you level up.
- Built solo in 12 weeks (Oct 2022 - Jan 2023).

## What I built
- **Spawn director:** scales bomb types and spawn rate with intensity.
- **Status effect system:** stacking rules, durations and modifiers for speed, damage and healing.
- **Data-driven skills and perks:** defined in JSON, so new ones need no code changes.
- **Line-of-sight blast damage:** distance falloff, and cover blocks explosions.
- **Intensity-based music:** tracks switch by tier, so the soundtrack was swapped without code changes.
- **Tutorial sequence:** a scripted walkthrough that teaches movement, skills and avoiding bombs.

## Controls
The game starts with a built-in tutorial that teaches the controls. Follow it on your first launch.

## Open the project
Unity 2022.3.62f3. Open this folder in Unity Hub and load `Assets/Scenes/ManagerScene`.

## Tech
Unity, C#, TextMeshPro, Universal Render Pipeline.

## Credits
Music, sound effects, voice and font credits are in [CREDITS.md](CREDITS.md).