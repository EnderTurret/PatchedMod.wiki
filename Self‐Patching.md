Self-patching refers to patching your own files. It's an easy way to dynamically alter your own files' contents based on the runtime environment, like what mods/packs are loaded or what configuration options are selected. It's also one of the primary uses of Patched, beyond patching vanilla or other peoples' files.

For example, suppose you're adding a dungeon and want to have automatic compatibility with some other mods when they're present by including their items in the dungeon's loot. Perhaps you also want a configuration option to turn it off, if desired. While you *could* achieve this using mod-loader hooks like (Neo)Forge's `LootTableLoadEvent` or whatever Fabric API offers, you could alternatively achieve it easily using Patched. (And if you're actually developing a data pack, not a mod, then Patched is your *only* option, unless you want to spin off 300 compatibility data packs.) Let's say this is your loot table:

```json5
{
  "type": "minecraft:chest",
  "pools": [
    {
      "entries": [
        {
          "type": "minecraft:item",
          "name": "minecraft:bone",
          "weight": 50
        },
        {
          "type": "minecraft:item",
          "name": "minecraft:bone_block",
          "weight": 10
        }
      ],
      "rolls": 4
    }
  ]
}
```

Yes, this loot table is a bit plain, and the loot functions are missing, but it's only serving as an example. Now let's say some other mods `morebones` and `animalseverywhere` add extra bone items you want to include in your loot table. Specifically, the first mod adds 'rare bones' and the second adds animal bones, and you want separate rolls for both. Again, this can be achieved using other means but lets try to use Patched for this:

```json5
// patches/morebones_compatibility.json.patch
[
  {
    "op": "test",
    "type": "patched:mod_loaded",
    "value": "morebones"
  },
  {
    "op": "add",
    "path": "/pools/-",
    "value": {
      "entries": [
        {
          "type": "minecraft:item",
          "name": "morebones:prismatic_bone",
          "weight": 5
        },
        {
          "type": "minecraft:item",
          "name": "morebones:diamond_bone",
          "weight": 10
        },
        {
          "type": "minecraft:item",
          "name": "morebones:ruby_bone",
          "weight": 15
        }
      ],
      "rolls": 1
    }
  }
]
```

```json5
// patches/animalseverywhere_bone_compatibility.json.patch
[
  {
    "op": "test",
    "type": "patched:mod_loaded",
    "value": "animalseverywhere"
  },
  {
    "op": "add",
    "path": "/pools/-",
    "value": {
      "entries": [
        {
          "type": "minecraft:item",
          "name": "animalseverywhere:rat_bone",
          "weight": 30
        },
        {
          "type": "minecraft:item",
          "name": "animalseverywhere:coyote_bone",
          "weight": 30
        },
        {
          "type": "minecraft:item",
          "name": "animalseverywhere:bear_bone",
          "weight": 30
        }
      ],
      "rolls": 2
    }
  }
]
```

```json5
// loot_tables/chests/bones.json.patch
[
  {
    "op": "include",
    "path": "morebones_compatibility"
  },
  {
    "op": "include",
    "path": "animalseverywhere_bone_compatibility"
  }
]
```

This series of patches may seem complicated but it's actually pretty simple. The `bones.json` patch is the primary one which gets applied when the loot table is loaded. Then, that patch *includes* the other two compatibility patches. Then, each compatibility patch checks if their respective mod is loaded and if so adds a new loot pool.

This methodology actually comes with a few benefits!

First, it makes it clear that the loot table *has* compatibility changes, since the patches and patched file are both visible using Patched's commands. This means that modpack developers won't have to spend as much time figuring out where these mystery changes are coming from, since code-based modifications are *completely invisible* unless you emit a log message (which unnecessarily bloats the log file in many cases).

Second, it makes it possible for data packs or modpack developers to change out the loot table wholesale if needed, without loot modifications mysteriously sneaking in. (Yes, Neo/Forge, among other loaders, *does* avoid invoking these hooks when the loot table is replaced, but as far as I'm aware this does not respect priority; if anyone replaces a loot table, the hook is not called for that table. It is possible that Fabric and Quilt do similar things to prevent accidental modifications, but it could also just be the wild west over there.)