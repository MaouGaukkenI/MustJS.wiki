Utility functions for creating **multiple or specialized Create recipes** using MustJS.

These functions combine existing Create recipe helpers to simplify the creation of recipe families, tiered systems, and more complex processing chains.

---

## Pressing Pairs

Creates multiple Create pressing recipes by pairing item outputs with item tags.

* **Machine:** mechanical press and depot.

* **Outputs:** array of item identifiers.

* **Inputs:** array of item tag identifiers.

* **Pairing:** each output is paired with the input tag at the same index.

* **Typical use:** creating metal sheet recipes for multiple materials.

* **Code:**

```javascript
pressingPairs(
    e,
    [
        "create:iron_sheet"
    ],
    [
        "c:ingots/iron"
    ]
);
```

Each input is converted into an item tag ingredient using `itemInputTag()`.

---

## Sequence Deploy

Creates multiple deploying recipes and optionally converts them into **Sequenced Assembly** recipes.

* **Base:** array of item identifiers used as the starting ingredients.

* **Outputs:** array of final item identifiers.

* **Deployment:** array of items used by the deployer.

* **Loops:** number of Sequenced Assembly repetitions for each recipe.

* **Behavior:** when the corresponding loop value is greater than `1`, a Sequenced Assembly recipe is created. Otherwise, a standard deploying recipe is created.

* **Typical use:** creating tiered mechanisms where some recipes require repeated processing.

* **Code:**

```javascript
const mechanism = [
    "createmechanisms:storage_mechanism"
];

const processor = [
    "ae2:engineering_processor"
];

const base = [
    "createmechanisms:zinc_mechanism"
];

const loop = [1, 1, 1, 4];

sequenceDeploy(
    e,
    processor,
    base,
    mechanism,
    loop
);
```

The item at each position in `press` is used as the deploying ingredient for the corresponding recipe.

---

## Processor Forge

Creates multiple AE2 processor recipes using **Create Sequenced Assembly**.

Each recipe starts with a printed circuit and sequentially deploys `ae2:printed_silicon` and `minecraft:redstone`.

* **Base:** printed processor circuit.

* **Output:** final AE2 processor.

* **Processes:** deploys printed silicon, followed by redstone.

* **Loops:** one processing loop.

* **Typical use:** creating AE2 processors through Create machinery.

* **Code:**

```javascript
const circuit = [
    "ae2:printed_engineering_processor"
];

const processors = [
    "ae2:engineering_processor"
];

processorForge(
    e,
    processors,
    circuit
);
```

---

## Enderiam Tier

Creates multiple Enderiam-tier **Sequenced Assembly** recipes.

Each recipe starts with an Enderium Plate and applies a predefined sequence of pressing, deploying, and filling operations.

* **Base:** `alltheores:enderium_plate`.

* **Output:** final Enderiam-tier mechanism.

* **Transitional:** incomplete mechanism used throughout the sequence.

* **Processes:**

  * Pressing
  * Deploying the input mechanism
  * Deploying an Enderium Gear
  * Deploying an Enderiam Mechanism
  * Filling with Enderiam Fluid
  * Filling with Enderiam Fluid again

* **Fluid:** `createmechanisms:enderiam_fluid`, 1000mb per filling operation.

* **Loops:** one processing loop.

* **Code:**

```javascript
enderiamTier(
    e,
    [
        "createmechanisms:advanced_fluid_mechanism"
    ],
    [
        "createmechanisms:enderiam_fluid_mechanism"
    ],
    [
        "createmechanisms:incomplete_enderiam_fluid_mechanism"
    ]
);
```

---

## Saw Recipe

Creates multiple shaped crafting recipes for different saw tiers.

Each recipe combines wooden components with a tier-specific material.

* **Machine:** crafting table.

* **Output:** tier-specific saw.

* **A:** wooden slab tag.

* **B:** wooden rod tag.

* **C:** tier-specific material.

* **Typical use:** generating saw recipes for multiple material tiers.

* **Code:**

```javascript
sawRecipe(
    e,
    [
        "createmechanisms:copper_saw"
    ],
    [
        itemInputKey("C", "minecraft:copper_ingot")
    ]
);
```

The recipe pattern is:

```text
B  
CB 
 CA
```

Where:

* `A` = `minecraft:wooden_slabs`
* `B` = `c:rods/wooden`
* `C` = tier-specific material

## Smithing Deploying

Creates both a **vanilla Smithing** recipe and a **Create Sequenced Assembly** recipe using deploying steps.

* **Output:** final item produced by the recipes.

* **Template:** item used as the Smithing Template and first deploying ingredient.

* **Base:** starting item used in both the Smithing recipe and Sequenced Assembly.

* **Addition:** item or item tag applied to the base item.

* **Tag:** determines whether `addition` is treated as an item tag. Defaults to `false`.

* **Stack:** amount of output items produced. Defaults to `0`, which uses the default output amount.

* **Processes:**

  * Creates a vanilla Smithing recipe.
  * Creates a Create Sequenced Assembly recipe.
  * Applies the template through the first deploying step.
  * Applies the addition through the second deploying step.
  * When `tag` is `true`, the addition is converted into an item tag ingredient.
  * When `stack` is greater than `0`, the specified amount of output items is produced.
  * Removes existing recipes that produce the specified output.

* **Typical use:** creating items that can be crafted through both Smithing and Create Sequenced Assembly.

* **Code:**

```javascript
smithing_deploying(
    e,
    'createmechanisms:portable_chute',
    'createmechanisms:zinc_mechanism',
    'create:chute',
    'minecraft:iron_ingot',
    false,
    1
);
```

---

## Portable Base Recipe

Creates a portable base recipe using the `smithing_deploying()` utility.

* **Output:** final portable item.

* **Casing:** item or item tag applied to the base.

* **Tag:** determines whether the casing is treated as an item tag. Defaults to `false`.

* **Template:** automatically uses `createmechanisms:zinc_mechanism`.

* **Base:** automatically uses `create:chute`.

* **Process:** internally calls `smithing_deploying()` using the predefined template and base.

* **Typical use:** creating portable versions of Create blocks or machines using a casing.

* **Code:**

```javascript
portable_base_recipe(
    e,
    'createmechanisms:portable_chute',
    'create:andesite_casing',
    false
);
```

When `ifTagCasing` is `true`, the casing is interpreted as an item tag instead of a specific item.

---

## Tag Saw Converter Recipe

Creates a **stonecutting recipe for every item contained in an item tag**.

* **Input Tag:** item tag containing the items that should be converted.

* **Outputs:** every item contained in the specified tag.

* **Machine:** Stonecutter.

* **Process:**

  * Retrieves all items contained in the specified item tag.
  * Creates one stonecutting recipe for each item.
  * Uses the entire tag as the recipe input.
  * Uses each individual item as the corresponding recipe output.
  * Removes existing recipes that produce each generated output.

* **Typical use:** creating a converter recipe for multiple items that share an item tag.

* **Code:**

```javascript
tag_saw_converter_recipe(
    e,
    'crafting:redstone_mechanism'
);
```

For example, if the tag contains:

```text
mod:item_a
mod:item_b
mod:item_c
```

the function generates recipes equivalent to:

```javascript
stonecutting(
    e,
    itemInputTag('crafting:redstone_mechanism'),
    itemOutput('mod:item_a')
);

stonecutting(
    e,
    itemInputTag('crafting:redstone_mechanism'),
    itemOutput('mod:item_b')
);

stonecutting(
    e,
    itemInputTag('crafting:redstone_mechanism'),
    itemOutput('mod:item_c')
);
```

The tag is resolved dynamically using:

```javascript
Ingredient.of(`#${inputTag}`).itemIds
```

This allows the function to automatically support all items currently contained in the specified tag.

