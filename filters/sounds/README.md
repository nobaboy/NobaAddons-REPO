# Sound Filters Schema

```json5
{
  // Text component; these are recommended to use translatable components, but this is not strictly required.
  name: {
    translate: "noba.filters.repo.chat.example",
    // A fallback must always be specified
    fallback: "Example Filter",
  },
  // Optional; a longer description to show in the UI alongside this filter
  description: {
    translate: "noba.filters.repo.chat.example.description",
    fallback: "An example filter!",
  },

  // Optional; additional configurable options that the user can enable/disable, which can be used with
  // the `option` condition type to determine if some messages should be filtered or not.
  // Options must be defined here for the user to be able to configure them.
  options: {
    // Defines an option with the ID 'first'
    first: {
      name: {
        translate: "noba.filters.repo.chat.example.option.first",
        fallback: "Example Option",
      },
      // Optional; defaults to false if not set
      default: true,
    },
  },

  when: {
    // see below for all supported types
    type: "sound",
    id: "minecraft:intentionally_empty",
  },

  // Optional; allows for requiring that certain conditions are met for this filter to be available to the user.
  // Uses the same condition types as enforced options.
  requires: {
    type: "self",
    min: "1.6.7",
  },
}
```

## Filter Conditions

<details open>
<summary>Common Conditions</summary>

These conditions are shared between sound and chat filters.

```json5
{
  type: "all",
  conditions: [/* ... */],
}
```

```json5
{
  type: "any",
  conditions: [/* ... */],
}
```

```json5
{
  type: "not",
  condition: {
    type: "false",
  },
}
```

```json5
{
  type: "island",
  island: "torrhus_canyon",
}
```

```json5
{
  type: "option",
  id: "first",
  is: true, // optional
}
```

</details>

<details open>
<summary>Sound</summary>

```json5
{
  type: "sound",
  id: "minecraft:intentionally_empty",
}
```

</details>

<details open>
<summary>Cause</summary>

```json5
{
  type: "cause",
  id: "SOUND_PACKET",
}
```

Available causes:

- `SOUND_PACKET`
- `ENTITY_SOUND_PACKET`
- `ENTITY_TICK`
- `ENTITY_DATA_UPDATE`
- `LEVEL_EVENT`
- `SCREEN` (not currently implemented as of writing this)
- `DELAYED`
- `UNKNOWN`

</details>

<details open>
<summary>Position</summary>

```json5
{
  type: "position",
  // Use /nobadebug aabb to draw these in the world
  box: [
    [-133.0, 71.0, -6.0],
    [-78.0, 93.0, 79.0],
  ],
}
```

</details>

<details open>
<summary>Pitch</summary>

```json5
{
  type: "pitch",
  pitch: 0.5,
}
```

```json5
{
  type: "pitch_range",
  min: 0.2,
  max: 0.7,
}
```

</details>

<details open>
<summary>Volume</summary>

```json5
{
  type: "volume",
  pitch: 0.5,
}
```

```json5
{
  type: "volume_range",
  min: 0.2,
  max: 0.7,
}
```

</details>
