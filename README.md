# Rug base

The woven ground, backing and bound edge of an adjustable rug for Blender.

![A navy rug ground with a border line and a round red one with diamonds](images/preview.jpg)

- **Five patterns:** plain, border, stripes, blocks and diamonds
- **Square or round,** in any size
- **Lies like a real rug:** gentle waves and curled corners
- **A bound edge,** wrapped in yarn
- **Three detail levels:** for 4K close-ups, normal shots and backgrounds
- **CC0:** free for anything, with no credit needed

## Quick start

1. **For an adjustable one,** open `Rug base.blend`, or append the **Rug base** object to your scene. Select it and change the settings in its **Rug base** modifier.
2. **For a common size,** use the settings under [Common sizes](#common-sizes).
3. Replace the placeholder materials: **Ground** and **Edge** go with [Rug yarn](https://github.com/StoryUniverseStudio/rug-yarn), and **Back** with [Canvas](https://github.com/StoryUniverseStudio/canvas).

It lies on its origin, in the middle of the underside. Made and tested in Blender 5.3. Older versions haven't been tested.

## Settings

| Setting | What it does |
|---|---|
| Pattern | Plain, Border, Stripes, Blocks or Diamonds |
| Length, Width | The size of the rug |
| Round | Makes an oval, or a circle where the length and width match |
| Thickness | Of the backing, without the pile |
| Tuft spacing | At Hero. Each square of the ground grows one tuft |
| Border | From the edge to the border line |
| Edge width | Of the bound edge |
| Waves, Curled corners | Places that don't lie quite flat |
| Seed | Slightly different for each number |
| Edge wear | Marks rubbed places, for materials that show wear |
| Ground, Back, Edge | The materials |
| Detail | Hero, Standard or Background |

This is only the ground. [Rug pile](https://github.com/StoryUniverseStudio/rug-pile) grows the yarn on it, and [Rug](https://github.com/StoryUniverseStudio/rug) puts the two together.

## Common sizes

These are settings, not finished files. Each one is under `presets` in [asset.json](asset.json), so you can set the same numbers yourself, or have a finished shape made. For that you need [Asset format](https://github.com/StoryUniverseStudio/asset-format) in a folder beside this one:

```
blender -b --factory-startup --python-exit-code 1 -P ../asset-format/compile.py -- asset.json --library .. --make "rug-base-1830:Hero"
```

| Object | Size | What it is |
|---|---|---|
| Rug base 1830 | 1.84 × 1.23 m | 4 by 6 ft |
| Rug base 900 | 0.91 × 0.61 m | A striped doormat |
| Rug base round 1200 | 1.21 × 1.21 m | Round, with diamonds |

## Where the design comes from

The usual sizes are from shop listings of small rugs. The weave, waves and edge are estimates.

## Changing the design

You don't need any scripts to use this. The one that makes the Blender file is in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), with those for our other assets.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

The picture uses [Rug yarn](https://github.com/StoryUniverseStudio/rug-yarn) and [Canvas](https://github.com/StoryUniverseStudio/canvas).

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Blender Python scripts that generate the models and materials, rendered the previews and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.1.0:** at Background, thin pattern lines are kept, and it stores `shade` for the yarn. Hero and Standard are the same as before
- **1.0.0:** first version
