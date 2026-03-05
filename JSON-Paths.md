Json paths are used to identify an element in a json document. They are defined by the [RFC 6901 specification](https://datatracker.ietf.org/doc/html/rfc6901) (although they're called 'JSON pointers' there.) For example, here are some json paths:

```json5
// the path "" points here
{
  "a": { // the path "/a" points here
    "b": [ // the path "/a/b" points here
      7,
      2 // the path "/a/b/1" points here
    ]
  }
}
```

Paths are made up of components separated by forward slashes. For example, the path `/a/b/1` is made of the components "", "a", "b", and "1". Each component identifies a particular sub-element.

Path components can be:
* a number, referring to either the corresponding index in an array or the value associated with the corresponding key in an object
* a single dash, referring to *after* the end of an array (only in `add` patches), otherwise in objects it refers to the value associated with `-`
* anything else, referring to the value associated with the corresponding key in an object

If a component cannot find its corresponding element, or if the parent element is not the correct type, then an error is raised.

### Escaping

Since `/` has a special meaning (delimiting path components), there is a way to 'escape' the slashes by using tildes:

| Escape sequence | Meaning |
| --------------- | ------- |
| `~0`            | `~`     |
| `~1`            | `/`     |

## Absolute paths

Absolute paths were added in version `9.0.0` and allow one to traverse starting from root document. An absolute path can be formed by prefixing any path with a caret (`^`), for example, `^/a/b/1`.

The purpose of these paths is to make touching the rest of the document possible from inside a [`find` patch](https://github.com/EnderTurret/PatchedMod/wiki/Find-Operation). For example, suppose you want to copy all of the numbers in the following document into `number_list`:

```json5
{
  "numbers": {
    "minecraft:stick": 16,
    "minecraft:dirt": 1,
    "minecraft:iron_block": 9
  },
  "number_list": []
}
```

One might write the following `find` patch:

```json5
{
  "op": "find",
  "path": "/numbers",
  "multi": true
  "then": {
    "op": "copy",
    "path": "^/number_list/-",
    "from": ""
  }
}
```

This would then result in:

```json5
{
  "numbers": {
    "minecraft:stick": 16,
    "minecraft:dirt": 1,
    "minecraft:iron_block": 9
  },
  "number_list": [
    16, // copied from /numbers/minecraft:stick by file/PackName
    1, // copied from /numbers/minecraft:dirt by file/PackName
    9 // copied from /numbers/minecraft:iron_block by file/PackName
  ]
}
```

### Placeholders

Placeholders are a new sort of path element that allow one to reuse the name/index of the current element being examined in a `find` patch. A placeholder path element is defined with the syntax `{name}`, such as in `^/object/{key}/type`.

For example, suppose you have a document like the following, and want to change one of the `amounts` based on the corresponding name in `items`:

```json5
{
  "items": [
    "wool",
    "rotten_flesh",
    "diamond"
  ],
  "amounts": [
    4,
    21,
    3
  ]
}
```

One might write a `find` patch such as this:

```json5
{
  "op": "find",
  "path": "/items",
  "placeholder": "index",
  "test": {
    "path": "",
    "value": "rotten_flesh"
  },
  "then": [
    {
      "op": "replace",
      "path": "^/amounts/{index}",
      "value": 1
    }
  ]
}
```

This patch would result in the following change:

```json5
{
  "items": [
    "wool",
    "rotten_flesh",
    "diamond"
  ],
  "amounts": [
    4,
    1, // replaced by file/PackName
    3
  ]
}
```