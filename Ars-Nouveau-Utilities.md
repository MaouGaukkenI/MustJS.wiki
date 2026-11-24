<h1><span>Ars Nouveau Utilities</span></h1><p><code><span>ArsManipulator.js</span></code><span> provides the </span><code><span>crushingOutput()</span></code><span> helper for Ars Nouveau crushing recipes.</span></p><p><span>See </span><a href="#ars-nouveau-functions"><span>Ars Nouveau Functions</span></a><span> for recipe registration and usage.</span></p><div><hr></div><h2><span>Crushing Output</span></h2><pre><code><span>crushingOutput(id, chance, count, maxRange)</span></code></pre><p><span>Creates an output object consumed by </span><code><span>ars_crushing()</span></code><span>.</span></p><h3><span>Parameters</span></h3>
Parameter | Validation
-- | --
id | Non-empty string.
chance | Finite number between 0 and 1, inclusive.
count | Positive integer.
maxRange | Positive, finite number.

<blockquote><p><span>These formats are </span><strong><span>not interchangeable</span></strong><span>.</span></p></blockquote># Ars Nouveau Utilities

`ArsManipulator.js` provides the `crushingOutput()` helper for Ars Nouveau crushing recipes.

See [[Ars Nouveau Functions](https://github.com/MaouGaukkenI/MustJS/wiki/_new#ars-nouveau-functions)](#ars-nouveau-functions) for recipe registration and usage.

---

## Crushing Output

```javascript
crushingOutput(id, chance, count, maxRange)
```

Creates an output object consumed by `ars_crushing()`.

### Parameters

| Parameter | Validation |
|---|---|
| `id` | Non-empty string. |
| `chance` | Finite number between `0` and `1`, inclusive. |
| `count` | Positive integer. |
| `maxRange` | Positive, finite number. |

All four arguments are required by the current implementation.

### Return Value

```javascript
crushingOutput("minecraft:iron_ingot", 0.5, 3, 1)
```

Returns:

```javascript
{
    chance: 0.5,
    stack: {
        id: "minecraft:iron_ingot",
        count: 3
    },
    maxRange: 1
}
```

Invalid arguments produce a console error and return `null`.

The helper checks that `id` is a non-empty string. Item registry existence is checked later by `ars_crushing()`.

### Chance

Use a decimal probability between `0` and `1`.

```javascript
crushingOutput("minecraft:flint", 0.25, 1, 1)
```

In this example, `0.25` represents a **25% chance**.

### Count and maxRange

- `count` is written to `stack.count`.
- `maxRange` is forwarded unchanged to the Ars Nouveau recipe output.
- MustJS does not calculate a minimum/maximum interval or roll an amount itself.

> **Important:** Do not interpret `maxRange` as a MustJS equivalent of LootJS's `[min, max]` syntax. Its runtime behavior belongs to the Ars Nouveau recipe implementation.

### Recipe Example

```javascript
ServerEvents.recipes(e => {
    ars_crushing(
        e,
        [
            crushingOutput("minecraft:sand", 1, 1, 1),
            crushingOutput("minecraft:flint", 0.1, 1, 1)
        ],
        itemInput("minecraft:gravel"),
        false
    );
});
```

### Different Output Formats

The output helpers generate different structures and are intended for different consumers.

| Helper | Structure | Consumer |
|---|---|---|
| `itemOutput()` | `{ id }` | Recipes expecting a regular item output. |
| `itemOutputStack()` | `{ id, count }` | Recipes expecting a regular item stack output. |
| `crushingOutput()` | `{ chance, stack: { id, count }, maxRange }` | `ars_crushing()`. |
| `lootPoolOutput()` | `{ output, stack, weight }` | `lootAddLootTable()`. |

> These formats are **not interchangeable**.