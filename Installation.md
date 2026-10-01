## For users and data/resource pack developers

The mod can be obtained on either [Modrinth](https://modrinth.com/mod/patched) or [CurseForge](https://www.curseforge.com/minecraft/mc-mods/patched).
Just drop it in the `mods` folder and things should just work.
On Fabric and Quilt you will also need the corresponding API installed, although on newer versions Patched can run without them in a sort of degraded functionality mode.

## For modpack developers

See [the for users section](#for-users-and-dataresource-pack-developers).

There are many options for loading modpack-specific data packs and resource packs:
* Data packs and resource packs can be packaged as mods on basically any mod loader (see your mod loader's documentation for how — usually it's just a mod with no entrypoints, although on MCForge it requires the `lowcodefml` loader)
* Data packs and resource packs can be loaded using a "global data packs" mod: (in no particular order) [Open Loader](https://modrinth.com/mod/open-loader), [Paxi](https://modrinth.com/mod/paxi), [Global Packs](https://modrinth.com/mod/globalpacks), [Moonlight](https://modrinth.com/mod/moonlight) (data packs only), etc.
* Data packs and resource packs can be loaded using [KubeJS](https://modrinth.com/mod/kubejs), but only zip packs are supported; folder packs will not work
* Resource packs can be force-enabled and hidden using [Resource Pack Overrides](https://modrinth.com/mod/resource-pack-overrides) (and possibly other mods I'm not aware of)

If you have version control set up for your modpack, the best option will likely be a global data/resource packs mod with folder data packs, since zip packs don't usually play nicely with git (and other forms of version control).

## For modders

For modders, Patched can be added to your dev environment using Modrinth's maven.
(Technically one could also use CurseForge instead via CurseMaven, but then you have to deal with file/project ids and it all gets kind of messy.)

```gradle
maven {
    name = 'Modrinth'
    url = 'https://api.modrinth.com/maven'
    content {
        includeGroup 'maven.modrinth'
    }
}
```

Next, you can add Patched as a dependency:

> [!NOTE]
> Older versions of Patched that do not include the platform in the version number require you to substitute the version number for the version ID (something like 'EddDSwpM') instead.

#### On NeoForge (>1.20.1)

```gradle
implementation 'maven.modrinth:patched:<version>+<minecraft version>-neoforge'
// E.g., implementation 'maven.modrinth:patched:9.0.0+1.21.1-neoforge'
```

#### On Forge (≤1.20.1)

```gradle
implementation fg.deobf('maven.modrinth:patched:<version>+<minecraft version>-forge')
// E.g., implementation 'maven.modrinth:patched:9.0.0+1.20.1-forge'
```

#### On Fabric / Quilt

```gradle
modImplementation 'maven.modrinth:patched:<version>+<minecraft version>-<platform>'
// E.g., modImplementation 'maven.modrinth:patched:9.0.0+1.21.1-fabric'
```

### Patched metadata in the mod metadata

As of `7.1.0+1.21.1` (and backported to `3.3.0+1.20.1`), mods can optionally place the `patched` block that would normally be in the `pack.mcmeta` in their loader-specific metadata instead.
What this looks like for each loader is described below.
Regardless, the overall structure is identical to that of the `patched` `pack.mcmeta` block.

**Note**: if you have multiple packs in your mod, this metadata *may or may not* apply to all of them.

#### On (Neo)Forge

The Patched metadata can be placed in your (`neoforge.`)`mods.toml` like so:

```toml
[modproperties.<mod id>.patched]
    format_version = 1 # This tells Patched we want to patch things.

# Declares a "dynamic patch", i.e. a patch applying to more than one file.
# Few mods will need this functionality, but it's shown here for better understanding of how the declaration translates into TOML.
# This example applies a patch to every biome file.
[[modproperties.<mod id>.patched.patch_targets]]
    pack_type = "server_data"
    patch = "remove_all_biome_features"
    targets = [
        { namespace = ["minecraft"], path = [{ pattern = "worldgen/biome/.*\\.json" }] }
    ]
```

#### On Fabric

The Patched metadata can be placed in your `fabric.mod.json` like so:

```json5
{
  // alongside the rest of your mod metadata:
  "custom": {
    "patched": {
      "format_version": 1,
      "patch_targets": [
        {
          "pack_type": "server_data",
          "patch": "remove_all_biome_features",
          "targets": [
            {
              "namespace": ["minecraft"],
              "path": [
                {
                  "pattern": "worldgen/biome/.*\\.json"
                }
              ]
            }
          ]
        }
      ]
    }
  }
}
```

#### On Quilt

The Patched metadata can be placed in your `quilt.mod.json` like so:

```json5
{
  // alongside the rest of your mod metadata:
  "patched": {
    "format_version": 1,
    "patch_targets": [
      {
        "pack_type": "server_data",
        "patch": "remove_all_biome_features",
        "targets": [
          {
            "namespace": ["minecraft"],
            "path": [
              {
                "pattern": "worldgen/biome/.*\\.json"
              }
            ]
          }
        ]
      }
    ]
  }
}
```

This is similar to the Fabric version, but with the important detail that there's no `custom` block.