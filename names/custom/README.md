# Developer's own names

A file here replaces the game's names: `<LANG>.json`, the same shape as `../<LANG>.json`, but handwritten. The library
tool merges it over the game's names when it builds the repository: a category id or a label column named here wins.

```json
{
  "categories": { "1": "MY PRIMITIVES" },
  "labels": { "SequenceText": ["1", "2", "... 40 values"] }
}
```

Only a developer adds these files; the program never changes them. Without a file, the game's names are used; without
those, a shape is shown by its number.
