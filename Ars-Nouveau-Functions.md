<h1><span>Ars Nouveau Functions</span></h1><p><span>MustJS provides helper functions for creating </span><strong><span>Ars Nouveau recipes</span></strong><span> through KubeJS.</span></p><h2><span>Requirements and Generated Files</span></h2><p><span>Install </span><strong><span>Ars Nouveau</span></strong><span> and </span><strong><span>KubeJS</span></strong><span> to use these recipes.</span></p><p><span>The MustJS </span><code><span>generateArs</span></code><span> configuration option controls the generation of the following files:</span></p><pre><code><span>kubejs/server_scripts/MustJs/Addons/Ars/ArsNouveau.js
kubejs/server_scripts/MustJs/Addons/Ars/ArsManipulator.js</span></code></pre><p><span>Additional helpers used by this module:</span></p><ul><li><p><code><span>ItemManipulator.js</span></code><span>: Handles item inputs, tags, and outputs.</span></p></li><li><p><code><span>ArsManipulator.js</span></code><span>: Handles crushing outputs.</span></p></li><li><p><code><span>Remove.js</span></code><span>: Required by the current </span><code><span>ars_enchant()</span></code><span> implementation.</span></p></li></ul><p><span>Place custom recipe scripts </span><strong><span>outside the generated </span></strong><code><strong><span>MustJs</span></strong></code><strong><span> directory</span></strong><span>.</span></p><h2><span>Event Context</span></h2><p><span>Register recipes inside the KubeJS recipe event:</span></p><pre><code><span>ServerEvents.recipes(e =&gt; {
    // Ars Nouveau recipes here.
});</span></code></pre><p><span>Pass </span><code><span>e</span></code><span> as the first argument to every recipe function.</span></p><p><span>The </span><code><span>rgb()</span></code><span> and </span><code><span>crushingOutput()</span></code><span> functions only create data objects and do not receive the recipe event.</span></p><blockquote><p><span>The following examples define custom recipes; they are not descriptions of Ars Nouveau's default recipes.</span></p></blockquote><div><hr></div><h2><span>Enchanting Apparatus</span></h2><pre><code><span>enchanting_apparatus(e, output, input, reagent, sourceCost, KeepNBT)</span></code></pre><p><span>Creates an </span><code><span>ars_nouveau:enchanting_apparatus</span></code><span> recipe.</span></p><h3><span>Parameters</span></h3>
Parameter | Description
-- | --
e | KubeJS recipe event.
output | Result created with itemOutput() or itemOutputStack().
input | Non-empty array of pedestal ingredients.
reagent | One main ingredient object.
sourceCost | Positive, finite Source cost.
KeepNBT | Boolean forwarded as keepNbtOfReagent.

<h3><span>Example</span></h3><pre><code><span>ServerEvents.recipes(e =&gt; {
    casterTome(
        e,
        "Stone Breaker",
        "stone_breaker",
        "A projectile spell that crushes its target.",
        [
            "ars_nouveau:glyph_projectile",
            "ars_nouveau:glyph_crush"
        ],
        rgb(255, 100, 40)
    );
});</span></code></pre><p><span>The current implementation generates IDs using:</span></p><pre><code><span>createmechanisms:tomes/&lt;id&gt;</span></code></pre><p><span>For this example:</span></p><pre><code><span>createmechanisms:tomes/stone_breaker</span></code></pre><blockquote><p><strong><span>Implementation note:</span></strong><span> This namespace is hard-coded in the helper.</span></p></blockquote><p><span>Sound settings are also fixed:</span></p><pre><code><span>{
    family: "ars_nouveau:default",
    pitch: 1.0,
    volume: 1.0
}</span></code></pre><p><span>The function signature does not expose sound-family, pitch, or volume parameters.</span></p># Ars Nouveau Functions

MustJS provides helper functions for creating **Ars Nouveau recipes** through KubeJS.

## Requirements and Generated Files

Install **Ars Nouveau** and **KubeJS** to use these recipes.

The MustJS `generateArs` configuration option controls the generation of the following files:

```text
kubejs/server_scripts/MustJs/Addons/Ars/ArsNouveau.js
kubejs/server_scripts/MustJs/Addons/Ars/ArsManipulator.js
```

Additional helpers used by this module:

- `ItemManipulator.js`: Handles item inputs, tags, and outputs.
- `ArsManipulator.js`: Handles crushing outputs.
- `Remove.js`: Required by the current `ars_enchant()` implementation.

Place custom recipe scripts **outside the generated `MustJs` directory**.

## Event Context

Register recipes inside the KubeJS recipe event:

```javascript
ServerEvents.recipes(e => {
    // Ars Nouveau recipes here.
});
```

Pass `e` as the first argument to every recipe function.

The `rgb()` and `crushingOutput()` functions only create data objects and do not receive the recipe event.

> The following examples define custom recipes; they are not descriptions of Ars Nouveau's default recipes.

---

## Enchanting Apparatus

```javascript
enchanting_apparatus(e, output, input, reagent, sourceCost, KeepNBT)
```

Creates an `ars_nouveau:enchanting_apparatus` recipe.

### Parameters

| Parameter | Description |
|---|---|
| `e` | KubeJS recipe event. |
| `output` | Result created with `itemOutput()` or `itemOutputStack()`. |
| `input` | Non-empty array of pedestal ingredients. |
| `reagent` | One main ingredient object. |
| `sourceCost` | Positive, finite Source cost. |
| `KeepNBT` | Boolean forwarded as `keepNbtOfReagent`. |

Use `itemInput()` or `itemInputTag()` for ingredients.

### Example

```javascript
ServerEvents.recipes(e => {
    enchanting_apparatus(
        e,
        itemOutput("minecraft:diamond"),
        [
            itemInput("minecraft:gold_ingot"),
            itemInput("minecraft:gold_ingot"),
            itemInput("minecraft:amethyst_shard"),
            itemInput("minecraft:amethyst_shard")
        ],
        itemInput("minecraft:emerald"),
        2000,
        false
    );
});
```

> **Implementation note:** The current helper requires `sourceCost > 0`. A zero-cost recipe is rejected.

---

## Imbuement

```javascript
imbuement(e, output, input, pedestalItems, sourceCost)
```

Creates an `ars_nouveau:imbuement` recipe.

### Parameters

| Parameter | Description |
|---|---|
| `e` | KubeJS recipe event. |
| `output` | Item output object. |
| `input` | Main item or item-tag ingredient. |
| `pedestalItems` | Array of additional item or tag ingredients. May be empty. |
| `sourceCost` | Positive, finite Source cost. |

### Example: Without Additional Pedestal Ingredients

```javascript
ServerEvents.recipes(e => {
    imbuement(
        e,
        itemOutput("minecraft:amethyst_shard"),
        itemInput("minecraft:quartz"),
        [],
        500
    );
});
```

### Example: With Additional Pedestal Ingredients

```javascript
ServerEvents.recipes(e => {
    imbuement(
        e,
        itemOutput("minecraft:emerald"),
        itemInput("minecraft:amethyst_shard"),
        [
            itemInput("minecraft:gold_ingot"),
            itemInput("minecraft:lapis_lazuli")
        ],
        2000
    );
});
```

> **Implementation note:** The current implementation writes `count: 1` at the recipe's top level and forwards `output` separately. It does not derive that top-level count from `output.count`.

---

## Budding Conversion

```javascript
budding_conversion(e, output, input)
```

Creates an `ars_nouveau:budding_conversion` recipe.

Both `output` and `input` must be **block ID strings**, not objects created with item helpers.

### Example

```javascript
ServerEvents.recipes(e => {
    budding_conversion(
        e,
        "minecraft:budding_amethyst",
        "minecraft:amethyst_block"
    );
});
```

The IDs must be compatible with the Ars Nouveau recipe type.

> **Current implementation limitation:** The input validation mistakenly checks `output` again. Verify the input ID yourself until this validation is corrected.

---

## Scry Ritual

```javascript
scry_ritual(e, oreTag)
```

Creates an `ars_nouveau:scry_ritual` recipe.

The helper uses the same tag ID for both `augment` and `highlight`.

Pass the namespaced tag **without a leading `#`**.

### Example

```javascript
ServerEvents.recipes(e => {
    scry_ritual(e, "minecraft:diamond_ores");
});
```

> **Implementation note:** The current helper validates the tag through its item-tag validator. Ensure the corresponding block tag is also suitable for the ritual's highlighting behavior.

---

## Glyph

```javascript
glyph(e, output, input, expCost)
```

Creates an `ars_nouveau:glyph` recipe.

### Parameters

| Parameter | Description |
|---|---|
| `e` | KubeJS recipe event. |
| `output` | Existing glyph item represented by an item output object. |
| `input` | Non-empty array of item or item-tag ingredients. |
| `expCost` | Finite, non-negative experience cost. Zero is accepted. |

### Example

```javascript
ServerEvents.recipes(e => {
    glyph(
        e,
        itemOutput("ars_nouveau:glyph_crush"),
        [
            itemInput("minecraft:iron_pickaxe"),
            itemInput("minecraft:amethyst_shard")
        ],
        100
    );
});
```

Before registering the new recipe, the helper removes a recipe matching both conditions:

- Recipe type: `ars_nouveau:glyph`.
- Recipe ID: equal to `output.id`.

The new recipe receives a generated MustJS ID based on the following pattern:

```text
mustjs:glyph/<output_namespace>_<output_path>
```

> The helper does not remove every recipe producing the same glyph.

---

## Ars Enchant

```javascript
ars_enchant(e, enchantment, level, input, sourceCost)
```

Creates an `ars_nouveau:enchantment` recipe.

### Parameters

| Parameter | Description |
|---|---|
| `e` | KubeJS recipe event. |
| `enchantment` | Namespaced enchantment ID string. |
| `level` | Positive safe integer. |
| `input` | Non-empty array of pedestal item or tag ingredients. |
| `sourceCost` | Positive, finite Source cost. |

### Example

```javascript
ServerEvents.recipes(e => {
    ars_enchant(
        e,
        "minecraft:sharpness",
        1,
        [
            itemInput("minecraft:iron_sword"),
            itemInput("minecraft:amethyst_shard")
        ],
        2000
    );
});
```

The helper attempts to remove the existing recipe with this ID:

```text
ars_nouveau:<enchantment_path>_<level>
```

For the example above:

```text
ars_nouveau:sharpness_1
```

Enchantment resource-location syntax is checked during registration. Registry existence is checked after the datapack reload.

### Current Implementation Limitations

- Pass a string. Although the initial validation accepts `{ id: "..." }`, later code calls `.replace()` on the original argument and fails for objects.
- The helper strips the namespace before writing the recipe's `enchantment` field. Custom-namespace enchantments require a code correction before their IDs can be preserved reliably.
- `RemoveId()` from `Remove.js` must be available.

---

## Dispel Entity

```javascript
dispel_entity(e, entity, loot_conditions, loot_table)
```

Creates an `ars_nouveau:dispel_entity` recipe.

### Parameters

| Parameter | Description |
|---|---|
| `e` | KubeJS recipe event. |
| `entity` | Existing namespaced entity type ID. |
| `loot_conditions` | Array of native loot-condition JSON objects. |
| `loot_table` | Namespaced loot table ID. |

The helper accepts an empty conditions array. It forwards the conditions without validating each object's structure.

### Example with LootJS

The following example uses LootJS to create a loot table for the recipe.

```javascript
LootJS.lootTables(e => {
    lootAddLootTable(e, "dispel_trader_llama", [
        [
            lootPoolOutput(
                itemOutput("minecraft:emerald"),
                [1, 3],
                1
            )
        ]
    ]);
});

ServerEvents.recipes(e => {
    dispel_entity(
        e,
        "minecraft:trader_llama",
        [],
        "mustjs:lootjs/dispel_trader_llama"
    );
});
```

The table name passed to `lootAddLootTable()` is normalized to:

```text
mustjs:lootjs/dispel_trader_llama
```

Use that complete ID in `dispel_entity()`.

The recipe ID is generated from:

```text
mustjs:dispel_entity/minecraft_trader_llama
```

Loot table existence is checked after the datapack reload.

> LootJS is needed for the table-creation example, but `dispel_entity()` can also reference a table supplied by a datapack or another mod.

---

## Ars Crushing

```javascript
ars_crushing(e, output, input, place)
```

Creates an `ars_nouveau:crush` recipe.

### Parameters

| Parameter | Description |
|---|---|
| `e` | KubeJS recipe event. |
| `output` | Non-empty array of objects created with `crushingOutput()`. |
| `input` | Item or item-tag ingredient. |
| `place` | Boolean assigned to `skip_block_place`. Defaults to `false` when omitted or `null`. |

### Example

```javascript
ServerEvents.recipes(e => {
    ars_crushing(
        e,
        [
            crushingOutput("minecraft:gravel", 1, 1, 1),
            crushingOutput("minecraft:flint", 0.25, 1, 1)
        ],
        itemInput("minecraft:cobblestone"),
        false
    );
});
```

> **Important:** Despite the parameter name, `place: true` means **skip block placement**, because the value is forwarded directly to `skip_block_place`.

Always wrap outputs in an array, even when there is only one result:

```javascript
[
    crushingOutput("minecraft:gravel", 1, 1, 1)
]
```

> **Current implementation limitation:** The helper reads `output[0].stack.id` before validating the output array. Empty arrays, malformed first entries, or a `null` result from `crushingOutput()` can therefore cause an exception before the intended validation message.

See [[Ars Nouveau Utilities](https://github.com/MaouGaukkenI/MustJS/wiki/_new#ars-nouveau-utilities)](#ars-nouveau-utilities) for the output format.

---

## RGB Color

```javascript
rgb(r, g, b)
```

Returns an Ars Nouveau constant-color object.

### Example

```javascript
rgb(255, 40, 20)
```

Returns:

```javascript
{
    id: "ars_nouveau:constant",
    r: 255,
    g: 40,
    b: 20
}
```

`rgb()` does not validate or clamp its arguments.

When used with `casterTome()`, each channel must be a finite number between `0` and `255`, inclusive.

---

## Caster Tome

```javascript
casterTome(e, name, id, flavourText, spell, color)
```

Creates an `ars_nouveau:caster_tome` recipe.

### Parameters

| Parameter | Description |
|---|---|
| `e` | KubeJS recipe event. |
| `name` | Non-empty display name. |
| `id` | Local identifier using lowercase letters, numbers, `_`, `.`, or `-`. |
| `flavourText` | Non-empty description. |
| `spell` | Non-empty array of existing Ars Nouveau glyph item ID strings. |
| `color` | Constant-color object, normally created with `rgb()`. |

### Example

```javascript
ServerEvents.recipes(e => {
    casterTome(
        e,
        "Stone Breaker",
        "stone_breaker",
        "A projectile spell that crushes its target.",
        [
            "ars_nouveau:glyph_projectile",
            "ars_nouveau:glyph_crush"
        ],
        rgb(255, 100, 40)
    );
});
```

The current implementation generates IDs using:

```text
createmechanisms:tomes/<id>
```

For this example:

```text
createmechanisms:tomes/stone_breaker
```

> **Implementation note:** This namespace is hard-coded in the helper.

Sound settings are also fixed:

```javascript
{
    family: "ars_nouveau:default",
    pitch: 1.0,
    volume: 1.0
}
```

The function signature does not expose sound-family, pitch, or volume parameters.