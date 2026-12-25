# Chat Filters Schema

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
    type: "string",
    string: "An example chat message",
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
<summary>Strings</summary>

```json5
{
  type: "string",
  // optional; can be STRING, CLEANED (default), or LEGACY
  // STRING will provide the string as it was originally formatted
  // CLEANED provides the string with any legacy formatting codes stripped
  // LEGACY (not recommended in most cases) converts the message component to a string with legacy format codes
  input: "CLEANED",
  // at least one of the following is required, otherwise the filter will fail to load
  // if both are set, handle will be preferred with string used as a fallback
  handle: "example.handle", // read from data/strings.json5
  string: "Fallback string", // used if the above handle is not set or is missing
  // optional; can be EQUALS (default), STARTS_WITH, or CONTAINS
  // CONTAINS should always be combined with other conditions to limit the messages it can inadvertently match
  // (such as player messages copy/pasting the original message these filters target)
  mode: "EQUALS",
}
```

</details>

<details open>
<summary>Regex</summary>

```json5
{
  type: "regex",
  // optional; can be STRING, CLEANED (default), or LEGACY
  // STRING will provide the string as it was originally formatted
  // CLEANED provides the string with any legacy formatting codes stripped
  // LEGACY (not recommended in most cases) converts the message component to a string with legacy format codes
  input: "CLEANED",
  // at least one of the following is required, otherwise the filter will fail to load
  // if both are set, handle will be preferred with string used as a fallback
  handle: "example.handle", // read from data/regexes.json5
  pattern: "^[ ]+Example message",
  // optional; can be set to true to allow for partial matching of the above regex instead of requiring a full match
  partial: false,
}
```

</details>
