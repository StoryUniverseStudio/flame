# Flame

Adjustable flames for Blender that move, flicker and light their surroundings, with no simulation.

![A campfire at night, lit by its own flames](images/preview.jpg)

![A short loop of it moving](images/motion.gif)

- **Moves by itself:** press play. There is nothing to simulate, bake or cache
- **Real light:** in Cycles, the flames light everything around them, so the flicker always matches
- **Loops:** set a length, and it repeats exactly
- **Small files:** about 200 KB each, because every frame is calculated when it's needed
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. Append the **Flame** object from `Flame.blend`.
2. Press play.
3. Change the settings in its Geometry Nodes modifier. [Common sizes](#common-sizes) has some to start from.

Made and tested in Blender 5.3. **Older versions won't work,** because it uses new volume nodes.

## Settings

| Setting | What it does |
|---|---|
| Height | Roughly how high the flames reach |
| Width | Across the bottom |
| Tongue size | Thickness of each tongue of flame |
| Taper | How much the fire narrows towards the top |
| Fullness | From a few scattered tongues to a solid fire |
| Speed | 1 is natural. Lower is slow motion |
| Turbulence | How much the flames twist and break up |
| Wind | Leans the flames towards +X. 1 is about 45 degrees |
| Loop | Repeats exactly after this many seconds, divided by Speed. 0 never repeats |
| Start time | Seconds. Shows a different moment |
| Seed | A different fire for each number |
| Strength | How bright and thick the flames are |
| Flame | The flame material |
| Detail | Size of the smallest details |

- **Wind always blows towards +X.** Turn the object to change its direction.
- **To move or resize it,** use the settings and not the object's scale.
- **Don't animate Speed.** It changes the whole timeline, so the movement would jump.
- **To make two look different,** change **Seed**.

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "campfire-flames:Hero"
```

![Five fires, from a small flame to a tall one](images/kinds.jpg)

| Piece | Height | For |
|---|---|---|
| Small flame | 16 cm | Twigs, torches and stoves |
| Low flames | 30 cm | A fire burning down |
| Campfire flames | 70 cm | A campfire |
| Windy flames | 70 cm | A campfire in a strong breeze |
| Tall flames | 1.3 m | A bonfire |

The names and origins match at every level, so you can swap one level for another. The shape stays the same too.

## On a campfire

These fit **Burning campfire** from [Campfire](https://github.com/StoryUniverseStudio/campfire). Put **Campfire flames** in the middle, 4.5 cm above the ground, so that they start among the logs. For smoke above them, use [Smoke](https://github.com/StoryUniverseStudio/smoke). Neither is needed, and nothing is linked.

![Close-up at Hero detail](images/close-up.jpg)

## Light and colour

The material is called **Flame**. Three of its nodes are labelled:

- **Flame colours:** from the thin edges to the hottest parts
- **Brightness:** how bright the flames look
- **Light on surroundings:** how much brighter they are for everything they light. A camera set for flames would otherwise see dark surroundings. 1 is physically accurate, and 30 is the default

**If the ground looks speckled,** use more samples and denoising. For quick renders, set **Light on surroundings** to 1 and add a point light.

**In EEVEE,** the flames show up but don't light anything, so add a point light there too.

## Detail levels

![Hero, Standard and Background versions](images/detail-levels.jpg)

| Level | Smallest detail | Time to calculate a frame |
||---|---|---|
| Hero | 2 mm | About 1 second |
| Standard | 5 mm | 0.1 seconds |
| Background | 12 mm | 0.02 seconds |

Those are for **Campfire flames**, on the computer they were made on, and don't include rendering. Bigger pieces have bigger details.

## What it can't do

- **They don't react to anything.** Flames pass through logs and pots instead of bending round them.
- **There are no sparks.**

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. The shape and the material are both calculated. The campfire in the pictures is [Campfire](https://github.com/StoryUniverseStudio/campfire), which credits its own textures.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.0:** finished files are no longer stored here. Their settings are under `presets` in `asset.json`, and [Asset format](https://github.com/StoryUniverseStudio/asset-format) makes them. The script has moved to [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). The adjustable file is the same
- **1.0.0:** first version
