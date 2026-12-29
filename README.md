# Last Valkyrie: Survivors

A 2D survivors-like PC game set in a Norse world, made in Unity. You play as Hildr, a Valkyrie who fights growing hordes, explores the map and summons a boss when she is ready to face it.

**Status:** in development. This repository presents the project; the source code is private and can be shown on request.

![Summoning and fighting the Mountain Troll](media/boss-fight.gif)

## Gameplay

- **Fight and grow:** weapons attack automatically, and every level-up offers three choices of weapons and runes. Runes gain an awakening effect at their highest level.
- **Wing Dash:** fly through enemies without taking damage, cross obstacles and hit everything around the landing point.
- **Explore:** an open map with a village, farm, hunter camp and frozen pond, split into winter, green and autumn areas.
- **Risk and reward:** spend rings on chests that get more expensive with each one opened, or delay the boss for a stronger fight and a better reward.
- **Boss fight:** at minute 15 the arena is ready. The Mountain Troll uses clearly signalled hammer slams and falling rocks, and grows more furious over time.
- **Ragnarök:** after the boss, leave with your winnings or stay as the difficulty keeps rising. Dying here costs half of the Glory earned in the run.

![Combat and Wing Dash in the winter area](media/combat.gif)

| Boss arena | Signalled attacks | Exploration |
|---|---|---|
| ![Boss arena](media/boss.png) | ![Mountain Troll slam warning](media/troll-attack.png) | ![Winter forest and old battlefield](media/exploration.png) |

## Technical highlights

- **Data-driven design:** enemies, weapons, runes and waves are ScriptableObjects, so balance changes need no code
- **Object pooling:** enemies, projectiles, gems and damage numbers are reused to avoid garbage collection spikes with large hordes
- **Dual-grid terrain:** a custom system picks the right edge and corner tiles from painted map data
- **Map builder:** an editor tool that builds the whole map from a JSON layout
- **Boss logic:** attacks with ground warnings, a second phase triggered by health or time, and step-by-step enrage
- **Two-part difficulty curve:** gentle linear growth at first, then exponential
- **Atmosphere:** seasonal ambient effects, snowstorm, animated water and a darkening sky, mostly generated in code

## Built with

Unity 6.3 LTS, C#, Universal Render Pipeline (2D), Input System and TextMesh Pro. Pixel art is made with PixelLab, and AI-assisted tools are used during development.

## Developer

Designed and developed by [Emin Badur](https://github.com/eminbadur).
