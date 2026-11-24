<h1><span>LootJS Functions</span></h1><p><span>MustJS provides helpers for creating, inspecting, and modifying loot tables through LootJS.</span></p><p><strong><span>Related pages:</span></strong></p><ul><li><p><a href="LootJS-Utilities"><span>LootJS Utilities</span></a><span>: entries, pools, conditions, functions, and filters.</span></p></li><li><p><a href="LootJS-Modifiers"><span>LootJS Modifiers</span></a><span>: modifications to generated loot.</span></p></li></ul><h2><span>Requirements and generated files</span></h2><p><span>Install LootJS alongside KubeJS to use these helpers.</span></p><p><span>The MustJS </span><code><span>generateLootJS</span></code><span> configuration option controls generation of both files:</span></p><pre><code><span>kubejs/server_scripts/MustJs/Addons/LootJS/LootJS.js
kubejs/server_scripts/MustJs/Addons/LootJS/LootManipulator.js</span></code></pre><p><span>Examples using </span><code><span>itemOutput()</span></code><span> also require </span><code><span>ItemManipulator.js</span></code><span>.</span></p><p><span>Place your own scripts outside the generated </span><code><span>MustJs</span></code><span> directory, for example:</span></p><pre><code><span>kubejs/server_scripts/lootTables.js</span></code></pre><p><span>When </span><code><span>regenerateScripts</span></code><span> is enabled, MustJS deletes and rebuilds its generated directory when its configuration loads or reloads. When disabled, script generation, deletion, and README updates are skipped.</span></p><h2><span>Event context</span></h2><p><span>Create and edit loot tables inside </span><code><span>LootJS.lootTables</span></code><span>:</span></p><pre><code><span>LootJS.lootTables(e =&gt; {
    // Create or modify tables here.
});</span></code></pre><p><span>Create entries and call MustJS helpers inside the event callback. Calling a helper at the top level of another script may execute before the helper's defining file has loaded.</span></p><p><span>Use </span><code><span>LootJS.modifiers</span></code><span> for loot modifiers instead of table definitions.</span></p><h2><span>Create a table from nested pools</span></h2><pre><code><span>lootAddLootTable(e, name, pools)</span></code></pre>
Parameter | Description
-- | --
e | The LootJS.lootTables event.
name | Table ID or name without a namespace.
pools | Non-empty array of non-empty pool arrays.

<p><span>These operate on global modifier registrations. Removing a global modifier is different from removing an item with </span><code><span>lootModifierRemove()</span></code><span>.</span></p><h2><span>Additional native methods</span></h2><p><span>Use </span><code><span>lootCall()</span></code><span> for methods without a dedicated wrapper:</span></p><pre><code><span>lootCall(modifier, "methodName", argument1, argument2);</span></code></pre><p><span>The method must exist in the installed LootJS version. Unsupported methods log an error and return </span><code><span>null</span></code><span>.</span></p># LootJS Functions

MustJS provides helpers for creating, inspecting, and modifying loot tables through LootJS.

**Related pages:**
- [[LootJS Utilities](https://github.com/MaouGaukkenI/MustJS/wiki/LootJS-Utilities)](LootJS-Utilities): entries, pools, conditions, functions, and filters.
- [[LootJS Modifiers](https://github.com/MaouGaukkenI/MustJS/wiki/LootJS-Modifiers)](LootJS-Modifiers): modifications to generated loot.

## Requirements and generated files

Install LootJS alongside KubeJS to use these helpers.

The MustJS `generateLootJS` configuration option controls generation of both files:

```text
kubejs/server_scripts/MustJs/Addons/LootJS/LootJS.js
kubejs/server_scripts/MustJs/Addons/LootJS/LootManipulator.js
```

Examples using `itemOutput()` also require `ItemManipulator.js`.

Place your own scripts outside the generated `MustJs` directory, for example:

```text
kubejs/server_scripts/lootTables.js
```

When `regenerateScripts` is enabled, MustJS deletes and rebuilds its generated directory when its configuration loads or reloads. When disabled, script generation, deletion, and README updates are skipped.

## Event context

Create and edit loot tables inside `LootJS.lootTables`:

```javascript
LootJS.lootTables(e => {
    // Create or modify tables here.
});
```

Create entries and call MustJS helpers inside the event callback. Calling a helper at the top level of another script may execute before the helper's defining file has loaded.

Use `LootJS.modifiers` for loot modifiers instead of table definitions.

## Create a table from nested pools

```javascript
lootAddLootTable(e, name, pools)
```

| Parameter | Description |
|---|---|
| `e` | The `LootJS.lootTables` event. |
| `name` | Table ID or name without a namespace. |
| `pools` | Non-empty array of non-empty pool arrays. |

Each inner array becomes a separate loot pool. Build its entries with `lootPoolOutput()`.

Names without a namespace receive the prefix `mustjs:lootjs/`. Explicit namespaced IDs are preserved.

```javascript
LootJS.lootTables(e => {
    lootAddLootTable(e, "example_rewards", [
        [
            lootPoolOutput(itemOutput("minecraft:iron_ingot"), [1, 3], 20),
            lootPoolOutput(itemOutput("minecraft:diamond"), 1, 5)
        ],
        [
            lootPoolOutput(itemOutput("minecraft:emerald"), 1)
        ]
    ]);
});
```

This creates `mustjs:lootjs/example_rewards`.

Weights are relative selection weights within a pool, not independent percentage chances. Entries in different pools do not compete against each other.

The helper returns the created native LootJS table, or `null` when its validation fails.

Creating a table does not automatically assign it to an entity, block, or chest. Reference or connect the table where it should be used.

### Output fields

This helper builds entries from `output.id` and applies the separate stack and weight values.

It does not transfer `output.count`, `output.chance`, or other output fields into the generated entry.

Use:

```javascript
lootPoolOutput(itemOutput("minecraft:diamond"), [1, 3], 10)
```

For conditions, functions, and other entry options, use the builders documented in [[LootJS Utilities](https://github.com/MaouGaukkenI/MustJS/wiki/LootJS-Utilities)](LootJS-Utilities).

## Create a table with a callback

```javascript
lootCreateTable(e, id, type, configure)
```

| Parameter | Description |
|---|---|
| `id` | Explicit namespaced table ID. |
| `type` | Optional native `LootType`. |
| `configure` | Optional callback receiving the created table. |

Returns the created native table, or `null` if the event does not support creation.

To omit the type while providing a callback, pass `undefined` in the third position:

```javascript
LootJS.lootTables(e => {
    lootCreateTable(e, "mustjs:example_rewards", undefined, table => {
        lootCreatePool(table, pool => {
            lootPoolOptions(pool, {
                rolls: 1,
                entries: [
                    lootItem("minecraft:diamond", {
                        count: [1, 3],
                        weight: 1
                    }),
                    lootItem("minecraft:iron_ingot", {
                        count: [2, 5],
                        weight: 4
                    })
                ]
            });
        });
    });
});
```

Unlike `lootAddLootTable`, this wrapper does not add the `mustjs:lootjs/` prefix.

## Inspect and select tables

All functions below receive the `LootJS.lootTables` event as `e`.

| Function | Purpose |
|---|---|
| `lootTableIds(e, filter)` | Returns native table IDs, optionally filtered by a string or regular expression. |
| `lootHasTable(e, id)` | Checks whether a table exists. |
| `lootGetTable(e, id)` | Gets a table by its namespaced ID. |
| `lootGetBlockTable(e, block)` | Gets the table associated with a block. |
| `lootGetEntityTable(e, entity)` | Gets the table associated with an entity type. |
| `lootModifyTables(e, filters, configure)` | Selects tables using one filter or an array of filters. |
| `lootModifyTypeTables(e, types, configure)` | Selects tables using one `LootType` or an array of types. |
| `lootModifyBlockTables(e, blocks, configure)` | Selects tables associated with one or more blocks. |
| `lootModifyEntityTables(e, entities, configure)` | Selects tables associated with one or more entity types. |
| `lootClearTables(e, filter)` | Clears tables matching the supplied filter. |

For the `lootModify...` helpers, `configure` receives the native table collection, not an individual table. These helpers return that collection.

Supported filters and collection methods follow the installed LootJS version.

```javascript
LootJS.lootTables(e => {
    if (lootHasTable(e, "minecraft:entities/zombie")) {
        const table = lootGetTable(e, "minecraft:entities/zombie");
        lootTablePrint(table);
    }
});
```

## Native method access

```javascript
lootCall(target, method, ...args)
```

Calls a native method on an event, table, pool, entry, modifier, or other LootJS object.

```javascript
lootCall(table, "removeItem", "minecraft:rotten_flesh");
```

Arguments and return values pass through unchanged. If the method is unavailable, the helper logs an error and returns `null`.

This wrapper does not provide missing LootJS features or validate every native method signature.

---

# LootJS Utilities

These helpers create and configure native LootJS entries, pools, conditions, functions, and filters.

Call them inside the appropriate LootJS event callback.

## Simple pool output

```javascript
lootPoolOutput(output, stack, weight)
```

Creates a plain configuration object for `lootAddLootTable()`:

```javascript
{
    output: output,
    stack: stack,
    weight: weight
}
```

| Parameter | Accepted value |
|---|---|
| `output` | An item output object with an `id`, usually from `itemOutput()`. |
| `stack` | Positive integer, `[min, max]`, or omitted. |
| `weight` | Positive integer or omitted. |

Invalid scalar stack sizes and weights become `null`, leaving the native defaults in effect. Array ranges are forwarded and later validated by `lootAddLootTable()`.

For ranges, that validation requires two positive integers with `min <= max`.

```javascript
lootPoolOutput(itemOutput("minecraft:diamond"), [2, 6], 40)
```

This is a configuration object, not a native `LootEntry`.

## Entries with options

| Function | Purpose |
|---|---|
| `lootItem(item, options)` | Creates an item entry. |
| `lootTag(tag, expanded, options)` | Creates a tag entry. |
| `lootEmpty(options)` | Creates an empty entry. |
| `lootReference(table, options)` | Creates an entry referencing another loot table. |
| `lootComposite(kind, entries, options)` | Creates an alternative, sequence, or group entry. |
| `lootEntryOptions(entry, options)` | Applies options to an existing native entry. |

`lootComposite()` requires a non-empty array of child entries. Invalid kinds or empty arrays return `null`.

For `lootTag()`, options are the third argument. To omit the expansion flag, use:

```javascript
lootTag("minecraft:logs", undefined, { weight: 2 })
```

### Entry options

| Option | Behavior |
|---|---|
| `weight` | Calls `withWeight(value)`. |
| `quality` | Calls `withQuality(value)`. |
| `count` | Calls `setCount(value)`. |
| `chance` | Adds a `randomChance` condition. |
| `conditions` | Condition method descriptor or descriptor array. |
| `when` | Callback receiving the native condition builder. |
| `functions` | Function method descriptor or descriptor array. |
| `apply` | Callback receiving the native function builder. |

Example for a loot-table entry:

```javascript
lootItem("minecraft:diamond", {
    weight: 2,
    count: [1, 3],
    chance: 0.25
})
```

`chance: 0.25` means a 25% random-chance condition when evaluated. It does not guarantee one successful drop in every four attempts.

A conditional entry in a weighted pool is also subject to the pool's selection behavior.

Count functions on entries can behave differently in modifier events. Do not assume a table-entry count example behaves identically in `LootJS.modifiers`.

## Basic native entries

These wrappers forward arguments to `LootEntry` without applying the options object above.

| Function | Native builder |
|---|---|
| `lootEntryItem(item, ...args)` | `LootEntry.of(...)` |
| `lootEntryTag(tag, expanded)` | `LootEntry.tag(...)` |
| `lootEntryEmpty()` | `LootEntry.empty()` |
| `lootEntryReference(table)` | `LootEntry.reference(table)` |
| `lootEntryAlternative(...entries)` | `LootEntry.alternative(...)` |
| `lootEntrySequence(...entries)` | `LootEntry.sequence(...)` |
| `lootEntryGroup(...entries)` | `LootEntry.group(...)` |

- **Alternative:** uses the first successful child.
- **Sequence:** processes children until a condition fails.
- **Group:** processes all children.

The three composite wrappers take separate arguments. `lootComposite()` takes an array.

```javascript
lootEntryAlternative(
    lootItem("minecraft:diamond", { chance: 0.1 }),
    lootItem("minecraft:coal")
)
```

## Conditions, functions, and filters

| Function | Native target |
|---|---|
| `lootCondition(method, ...args)` | `LootCondition` |
| `lootFunction(method, ...args)` | `LootFunction` |
| `lootFilter(method, ...args)` | `ItemFilter` |
| `lootNumberProvider(method, ...args)` | `NumberProvider` |
| `lootRange(method, ...args)` | `Range` |
| `lootType(name)` | A `LootType` member, such as `CHEST` or `ENTITY`. |

These functions forward method names and arguments. Available methods depend on the installed LootJS version.

The general form is:

```javascript
lootBuilder(type, method, ...args)
```

Supported types:

- `entry`
- `condition`
- `function`
- `filter`
- `number`
- `range`
- `type`

## Method descriptors

```javascript
lootApply(builder, calls)
```

Applies one method descriptor or an array of descriptors to a native builder.

Descriptor format:

```javascript
{
    method: "methodName",
    args: [argument1, argument2]
}
```

Example inside an entry:

```javascript
lootItem("minecraft:diamond", {
    conditions: [
        { method: "randomChance", args: [0.25] }
    ],
    functions: [
        { method: "setCount", args: [[1, 3]] }
    ]
})
```

In `args: [[1, 3]]`, the outer array is the argument list. The inner array is the single range argument.

Invalid descriptors and unavailable methods are logged and skipped.

`lootApply()` returns the original builder; it does not chain replacement objects returned by individual method calls.

## Pool configuration

```javascript
lootPoolOptions(pool, options)
```

| Option | Purpose |
|---|---|
| `name` | Sets the pool name. |
| `rolls` | Sets the roll count or provider. |
| `bonusRolls` | Sets bonus rolls. |
| `conditions` | Applies condition descriptors. |
| `when` | Configures conditions with a callback. |
| `functions` | Applies function descriptors. |
| `apply` | Configures functions with a callback. |
| `entries` | Array of entries added to the pool. |

Example inside a pool callback:

```javascript
lootPoolOptions(pool, {
    rolls: 1,
    entries: [
        lootItem("minecraft:diamond", { weight: 1 }),
        lootEmpty({ weight: 9 })
    ]
});
```

## Table and pool helpers

| Function | Purpose |
|---|---|
| `lootAddEntry(pool, entry)` | Adds an item ID or native entry to a pool. |
| `lootFirstPool(table, configure)` | Gets or creates the first pool and optionally configures it. |
| `lootCreatePool(table, configure)` | Creates another pool and optionally configures it. |
| `lootTableClear(table)` | Clears the table's pools and functions. |
| `lootTableOnDrop(table, callback)` | Registers a callback receiving the loot context and rolled loot list. |
| `lootTablePrint(table)` | Prints the table for debugging. |

`lootFirstPool()` and `lootCreatePool()` return the native pool. Their optional callback receives that pool.

## Modifier descriptors

```javascript
lootModifierApply(modifier, calls)
```

Uses the same descriptor format as `lootApply()`:

```javascript
LootJS.modifiers(e => {
    const modifier = lootAddEntityModifier(e, "minecraft:zombie");

    lootModifierApply(modifier, [
        { method: "removeLoot", args: ["minecraft:rotten_flesh"] },
        { method: "addLoot", args: ["minecraft:apple"] }
    ]);
});
```

See [[LootJS Modifiers](https://github.com/MaouGaukkenI/MustJS/wiki/LootJS-Modifiers)](LootJS-Modifiers) for the dedicated modifier helpers.

---

# LootJS Modifiers

Loot modifiers change generated loot through `LootJS.modifiers`.

```javascript
LootJS.modifiers(e => {
    // Register modifiers here.
});
```

## Create a modifier

| Function | Target |
|---|---|
| `lootAddTableModifier(e, filter, configure)` | Loot tables. |
| `lootAddEntityModifier(e, filter, configure)` | Entity drops. |
| `lootAddBlockModifier(e, filter, configure)` | Block drops. |
| `lootCreateModifier(e, target, filter, configure)` | Explicit target: `"table"`, `"entity"`, or `"block"`. |

The optional `configure` callback receives the created modifier.

Each helper returns the native modifier, or `null` if creation is unsupported.

Filters pass through to LootJS. Accepted IDs, tags, regular expressions, types, and lists depend on the target method and installed LootJS version.

## Example: change zombie drops

```javascript
LootJS.modifiers(e => {
    const modifier = lootAddEntityModifier(e, "minecraft:zombie");

    lootModifierRemove(modifier, "minecraft:rotten_flesh");

    const rare = lootItem("minecraft:diamond", {
        chance: 0.1
    });

    lootModifierAdd(modifier, rare);
});
```

This removes rotten flesh from matching generated loot and adds a diamond entry with a 10% random-chance condition.

The diamond condition applies to that entry. It does not make the rotten-flesh removal conditional.

For a deterministic smoke test, temporarily set `chance` to `1`.

Create `rare` inside the callback so its helper is available when the event runs.

## Add, remove, and replace loot

| Function | Purpose |
|---|---|
| `lootModifierAdd(modifier, entries)` | Adds one entry or an array of entries. |
| `lootModifierAlternatives(modifier, entries)` | Adds alternatives, using the first successful child. |
| `lootModifierSequence(modifier, entries)` | Adds a sequence that stops when a condition fails. |
| `lootModifierRemove(modifier, filter)` | Removes matching generated loot. |
| `lootModifierReplace(modifier, filter, replacement, preserveCount, preserveComponents)` | Replaces matching loot, optionally preserving quantity and components. |
| `lootModifierModify(modifier, filter, callback)` | Modifies matching stacks with a callback that must return the resulting stack. |

`lootModifierAdd`, `lootModifierAlternatives`, and `lootModifierSequence` expand their entry arrays into native method arguments.

Example:

```javascript
LootJS.modifiers(e => {
    const modifier = lootAddEntityModifier(e, "minecraft:zombie");

    lootModifierReplace(
        modifier,
        "minecraft:rotten_flesh",
        "minecraft:leather",
        true
    );
});
```

When supplying `preserveComponents`, also supply `preserveCount` in its preceding position.

## Pools, groups, and custom actions

| Function | Purpose |
|---|---|
| `lootModifierPool(modifier, callback)` | Creates a pool configured by the callback. |
| `lootModifierGroup(modifier, callback)` | Creates an unfiltered nested group. |
| `lootModifierGroup(modifier, filter, callback)` | Creates a filtered nested group. |
| `lootModifierCustomAction(modifier, callback)` | Runs custom logic with the context and mutable loot bucket. |
| `lootModifierExperience(modifier, amount)` | Adds experience through the native modifier method. |
| `lootModifierLightning(modifier, damagePlayers)` | Adds a lightning effect with the supplied player-damage flag. |
| `lootModifierApply(modifier, calls)` | Applies native method descriptors. |

Amounts, filters, and callbacks follow the corresponding native LootJS APIs.

## Global loot modifiers

| Function | Purpose |
|---|---|
| `lootGlobalModifiers(e)` | Returns the native global loot modifier list. |
| `lootRemoveGlobalModifiers(e, filter)` | Removes global modifiers matching an ID or regular expression. |

These operate on global modifier registrations. Removing a global modifier is different from removing an item with `lootModifierRemove()`.

## Additional native methods

Use `lootCall()` for methods without a dedicated wrapper:

```javascript
lootCall(modifier, "methodName", argument1, argument2);
```

The method must exist in the installed LootJS version. Unsupported methods log an error and return `null`.