Functions for **removing and modifying existing recipes** using KubeJS.

These utilities can be used to remove recipes by their outputs, inputs, mods, types, or identifiers, as well as replace recipe inputs and outputs.

---

## Remove Output

Removes all recipes that produce any of the specified output items.

* **Filter:** recipe output.

* **Input:** array of item identifiers.

* **Typical use:** removing all recipes that produce a specific item.

* **Code:**

```javascript
RemoveOutput(
    e,
    [
        "minecraft:iron_ingot",
        "minecraft:gold_ingot"
    ]
);
```

---

## Remove Input

Removes all recipes that use any of the specified input items.

* **Filter:** recipe input.

* **Input:** array of item identifiers.

* **Typical use:** removing recipes that use specific ingredients.

* **Code:**

```javascript
RemoveInput(
    e,
    [
        "minecraft:iron_ore",
        "minecraft:gold_ore"
    ]
);
```

---

## Remove Mod

Removes all recipes belonging to the specified mods.

* **Filter:** recipe mod.

* **Input:** array of mod identifiers.

* **Typical use:** removing all recipes provided by a specific mod.

* **Code:**

```javascript
RemoveMod(
    e,
    [
        "create",
        "ae2"
    ]
);
```

---

## Remove Type

Removes all recipes matching the specified recipe types.

* **Filter:** recipe type.

* **Input:** array of recipe type identifiers.

* **Typical use:** removing all recipes of a specific type, such as smelting or blasting.

* **Code:**

```javascript
RemoveType(
    e,
    [
        "minecraft:smelting",
        "minecraft:blasting"
    ]
);
```

---

## Remove ID

Removes recipes using their specific recipe identifiers.

* **Filter:** recipe ID.

* **Input:** array of recipe identifiers.

* **Typical use:** removing specific recipes without affecting other recipes of the same type.

* **Code:**

```javascript
RemoveId(
    e,
    [
        "minecraft:iron_ingot_from_smelting_iron_ore",
        "minecraft:gold_ingot_from_smelting_gold_ore"
    ]
);
```

---

## Replace Input

Replaces a specified recipe input with a new ingredient.

* **Search:** input item identifier.

* **Replacement:** new item or ingredient.

* **Scope:** recipes containing the specified input.

* **Typical use:** replacing an ingredient used by multiple recipes.

* **Code:**

```javascript
ReplaceInput(
    e,
    "minecraft:iron_ingot",
    "minecraft:copper_ingot"
);
```

---

## Replace Output

Replaces a specified recipe output with a new item.

* **Search:** output item identifier.

* **Replacement:** new output item.

* **Scope:** recipes producing the specified output.

* **Typical use:** changing the result of existing recipes.

* **Code:**

```javascript
ReplaceOutput(
    e,
    "minecraft:iron_ingot",
    "minecraft:copper_ingot"
);
```

---

## Replace Item

Replaces a specified item in both recipe inputs and outputs.

* **Search:** item identifier.

* **Replacement:** new item.

* **Scope:** both recipe inputs and outputs.

* **Typical use:** replacing an item throughout existing recipes.

* **Code:**

```javascript
ReplaceItem(
    e,
    "minecraft:iron_ingot",
    "minecraft:copper_ingot"
);
```

This function combines `ReplaceInput()` and `ReplaceOutput()`.

---

## Replace Mod Input

Replaces a specified recipe input only in recipes belonging to a specific mod.

* **Filter:** recipe mod and recipe input.

* **Mod:** mod identifier used to filter the recipes.

* **Search:** input item or ingredient identifier.

* **Replacement:** new item or ingredient.

* **Scope:** only recipes from the specified mod that contain the specified input.

* **Typical use:** replacing an ingredient used by a specific mod without affecting recipes from other mods.

* **Code:**

```javascript
ReplaceModInput(
    e,
    "create",
    "minecraft:dried_kelp",
    "createmechanisms:rubber"
);
```

Only recipes that match both the specified mod and input are affected.

For example, the following:

```javascript
ReplaceModInput(
    e,
    "create",
    "minecraft:dried_kelp",
    "createmechanisms:rubber"
);
```

replaces `minecraft:dried_kelp` with `createmechanisms:rubber` in recipes belonging to the `create` mod, while recipes from other mods remain unchanged.

Internally, the function uses the mod and input as recipe filters:

```javascript
e.replaceInput(
    {
        mod: mod,
        input: input
    },
    input,
    Ingredient.of(new_input)
);
```

The `new_input` value is converted into a KubeJS ingredient using `Ingredient.of()`.
