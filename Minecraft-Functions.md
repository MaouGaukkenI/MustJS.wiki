# Minecraft Functions

Functions for creating recipes and modifying data using **Minecraft's native recipe systems** through KubeJS.

---

## Smelting

Creates a Minecraft smelting recipe.

* **Machine:** furnace.

* **Output:** a single item.

* **Input:** a single ingredient.

* **Experience:** amount of experience granted when the recipe is completed.

* **Time:** cooking time defined in ticks.

* **Typical use:** `raw iron → iron ingot`.

* **Code:**

```javascript
smelting(
    e,
    itemOutput("minecraft:iron_ingot"),
    itemInput("minecraft:raw_iron"),
    0.7,
    200
);
```

---

## Blasting

Creates a Minecraft blasting recipe.

* **Machine:** blast furnace.

* **Output:** a single item.

* **Input:** a single ingredient.

* **Experience:** amount of experience granted when the recipe is completed.

* **Time:** cooking time defined in ticks.

* **Typical use:** `raw iron → iron ingot`.

* **Code:**

```javascript
blasting(
    e,
    itemOutput("minecraft:iron_ingot"),
    itemInput("minecraft:raw_iron"),
    0.7,
    100
);
```

---

## Smoking

Creates a Minecraft smoking recipe.

* **Machine:** smoker.

* **Output:** a single item.

* **Input:** a single ingredient.

* **Experience:** amount of experience granted when the recipe is completed.

* **Time:** cooking time defined in ticks.

* **Typical use:** `beef → cooked beef`.

* **Code:**

```javascript
smoking(
    e,
    itemOutput("minecraft:cooked_beef"),
    itemInput("minecraft:beef"),
    0.35,
    100
);
```

---

## Shaped Crafting

Creates a Minecraft shaped crafting recipe.

* **Machine:** crafting table.

* **Output:** a single item or stack.

* **Inputs:** ingredients assigned to pattern keys.

* **Pattern:** grid of strings representing the crafting pattern.

* **Typical use:** recipes where the position of the ingredients matters.

* **Code:**

```javascript
shaped(
    e,
    itemOutput("minecraft:iron_pickaxe"),
    Object.assign(
        {},
        itemInputKey("A", "minecraft:iron_ingot"),
        itemInputTagKey("B", "c:rods/wooden")
    ),
    [
        "AAA",
        " B ",
        " B "
    ]
);
```

---

## Shapeless Crafting

Creates a Minecraft shapeless crafting recipe.

* **Machine:** crafting table.

* **Output:** a single item or stack.

* **Inputs:** multiple ingredients.

* **Order:** the position of the ingredients does not matter.

* **Typical use:** recipes where ingredients can be placed in any position.

* **Code:**

```javascript
shapeless(
    e,
    itemOutputStack("minecraft:stick", 4),
    [
        itemInputTag("minecraft:planks"),
        itemInputTag("minecraft:planks")
    ]
);
```

---

## Stonecutting

Creates a Minecraft stonecutting recipe.

* **Machine:** stonecutter.

* **Output:** a single item.

* **Input:** a single ingredient.

* **Typical use:** `stone → stone slab`.

* **Code:**

```javascript
stonecutting(
    e,
    itemInput("minecraft:stone"),
    itemOutput("minecraft:stone_slab")
);
```

---

## Smithing

Creates a Minecraft smithing transformation recipe.

* **Machine:** smithing table.

* **Output:** a single item.

* **Template:** smithing template ingredient.

* **Base:** item being upgraded or transformed.

* **Addition:** additional ingredient used in the transformation.

* **Typical use:** `diamond sword + netherite upgrade + netherite ingot → netherite sword`.

* **Code:**

```javascript
smithing(
    e,
    itemOutput("minecraft:netherite_sword"),
    itemInput("minecraft:netherite_upgrade_smithing_template"),
    itemInput("minecraft:diamond_sword"),
    itemInput("minecraft:netherite_ingot")
);
```

---

## Add Tag

Adds items to a Minecraft item tag.

* **Type:** item tag modification.

* **Tag:** identifier of the item tag to modify.

* **Items:** list of item identifiers to add to the tag.

* **Typical use:** adding custom or modded items to existing item tags.

* **Code:**

```javascript
ServerEvents.tags("item", e => {
    addTag(e, "mustjs:example_materials", [
        "minecraft:iron_ingot",
        "minecraft:copper_ingot"
    ]);
});
```

---
## Alternate

Creates two shapeless crafting recipes that allow two items to be converted into each other.

* **Machine:** crafting table.

* **Output:** each item is used as the output of the opposite conversion.

* **Inputs:** two items that can be converted into each other.

* **Direction:** creates recipes in both directions.

* **Amount:** each recipe requires one input item.

* **Typical use:** creating interchangeable items or alternative forms of the same material.

* **Code:**

```javascript
alternate(
    e,
    "minecraft:iron_ingot",
    "minecraft:iron_nugget"
);
```

This generates two shapeless recipes:

```text
iron nugget → iron ingot
iron ingot  → iron nugget
```

The function internally creates both recipes using `shapeless()`:

```javascript
shapeless(
    e,
    itemOutput(item_a),
    [itemInput(item_b)]
);

shapeless(
    e,
    itemOutput(item_b),
    [itemInput(item_a)]
);
```

This allows both items to be used as alternatives to each other.
