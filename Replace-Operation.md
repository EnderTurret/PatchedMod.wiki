The `replace` patch type *replaces* an *existing* element with another. It's like [`add`](https://github.com/EnderTurret/PatchedMod/wiki/Add-Operation), but raises an error if the element to be replaced isn't found. This is usually the patch type you want to use when replacing things.

A `replace` patch looks like this:

```json5
{
  "op": "replace", // specifies this is a replace patch
  "path": "/path/to/replaced/element", // specifies the path to the element being replaced
  "value": "some replacement element" // the element that the target will be replaced with
}
```

For example, suppose you want snowy wolves to spawn in more biomes:

```json5
// snowy.json.patch
{
  "op": "replace",
  "path": "/biomes",
  "value": "#moresnowwolves:snow_wolf_spawns"
}
```

```json5
// snowy.json (patched)
{
  // ...
  "biomes": "#moresnowwolves:snow_wolf_spawns" // replaced by file/MoreSnowWolves
}
```