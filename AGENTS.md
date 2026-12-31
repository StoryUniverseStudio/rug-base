# Rug base: notes for AI agents

The woven ground, backing and bound edge of an adjustable rug for Blender. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Use it from Python

```python
import bpy

with bpy.data.libraries.load("Rug base.blend", link=False) as (src, dst):
    dst.objects = ["Rug base"]
piece = dst.objects[0]
bpy.context.scene.collection.objects.link(piece)

modifier = piece.modifiers["Rug base"]
ids = {s.name: s.identifier for s in modifier.node_group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
getattr(modifier.properties.inputs, ids["Pattern"]).value = 'Diamonds'
getattr(modifier.properties.inputs, ids["Round"]).value = True
piece.update_tag()
```

## What to rely on

- **Origin:** the middle of the underside. **Length** is along X.
- **Material slots:** `Ground`, `Back`, `Edge`. **UVs:** `UVMap`, in metres.
- **Face attributes:** `pile` is 1 where yarn grows. `pattern` is 0, 1 or 2, for the three colours. `tone` differs from tuft to tuft. `shade` is only there at Background, and stands in for the light lost between tufts.
- **Faces:** about 306,000 at Hero, 74,000 at Standard and 22,000 at Background.
- Units are metres.

## Change it

The script is `rug-base/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring). Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Common sizes are `presets` in `asset.json`. Look at the edge close up, and at each pattern square and round.
