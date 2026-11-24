

# 📘 MustJS

**MustJS** is a utility library designed to simplify the creation of **Create recipes and recipe-related JSON objects** using KubeJS.

Instead of manually writing complex recipe structures, MustJS provides simple helper functions for creating recipes involving **items, fluids, and Create processing systems**.

## 🚀 Documentation

Explore the available utilities and functions below.

### ⚙️ Create Functions

Functions for creating recipes using machines and processes from **Create**.

[**View Create Functions →**](Create-Functions)

Includes utilities for:

- [Compacting](Create-Functions#compacting)
- [Crushing](Create-Functions#crushing)
- [Cutting](Create-Functions#cutting)
- [Deploying](Create-Functions#deploying)
- [Emptying](Create-Functions#emptying)
- [Filling](Create-Functions#filling)
- [Haunting](Create-Functions#haunting)
- [Item Application](Create-Functions#item-application)
- [Mechanical Crafting](Create-Functions#mechanical-crafting)
- [Milling](Create-Functions#milling)
- [Mixing](Create-Functions#mixing)
- [Pressing](Create-Functions#pressing)
- [Polishing](Create-Functions#polishing)
- [Splashing](Create-Functions#splashing)
- [Sequenced Assembly](Create-Functions#sequenced-assembly)
    

----------

### 🔧 Create Utility Functions

Higher-level utilities for creating multiple or specialized **Create recipes**.

[**View Create Utility Functions →**](Create-Utility-Functions)

Includes utilities for:

- [Pressing Pairs](Create-Utility-Functions#pressing-pairs)
- [Sequence Deploy](Create-Utility-Functions#sequence-deploy)
- [Processor Forge](Create-Utility-Functions#processor-forge)
- [Enderiam Tier](Create-Utility-Functions#enderiam-tier)
- [Saw Recipe](Create-Utility-Functions#saw-recipe)
- [Smithing Deploying](Create-Utility-Functions#smithing-deploying)
- [Portable Base Recipe](Create-Utility-Functions#portable-base-recipe)
- [Tag Saw Converter](Create-Utility-Functions#tag-saw-converter-recipe)

----------

### ✨ Ars Nouveau Functions

Helpers for Ars Nouveau recipes, glyphs, enchantments, entity dispelling, crushing, and caster tomes.

- [Ars Nouveau Functions](Ars-Nouveau-Functions)
- [Ars Nouveau Utilities](Ars-Nouveau-Utilities)

Includes:

- Enchanting Apparatus
- Imbuement
- Budding Conversion
- Scry Ritual
- Glyph Recipes
- Enchantment Recipes
- Dispel Entity
- Crushing Recipes
- RGB Colors
- Caster Tomes
- Crushing Output Objects

Register recipes inside `ServerEvents.recipes(e => { ... })`.

----------

### 🔷 Applied Energistics 2 Functions

Functions for creating recipes using systems and machines from Applied Energistics 2 (AE2).

[View AE2 Functions →](Applied-Functions)

Includes utilities for:

- [Inscriber](Applied-Functions#inscriber)
- [Transformation](Applied-Functions#transformation)
- [Charger](Applied-Functions#charger)

----------

### 🎁 LootJS Functions

Helpers for creating loot tables, configuring entries and pools, and modifying generated loot.

- [LootJS Functions](LootJS-Functions#lootjs-functions): table creation, lookup, and modification.
- [LootJS Utilities](LootJS-Functions#lootjs-utilities): entries, pools, conditions, functions, and filters.
- [LootJS Modifiers](LootJS-Functions#lootjs-modifiers): entity drops, block drops, and table modifiers.

Requires LootJS. Use `LootJS.lootTables` for table definitions and `LootJS.modifiers` for loot modifiers.

----------

### 🟩 Minecraft Functions

Functions for creating recipes using **Minecraft's native recipe systems** and modifying item tags through KubeJS.

[**View Minecraft Functions →**](Minecraft-Functions)

Includes utilities for:

- [Smelting](Minecraft-Functions#smelting)
- [Blasting](Minecraft-Functions#blasting)
- [Smoking](Minecraft-Functions#smoking)
- [Shaped Crafting](Minecraft-Functions#shaped-crafting)
- [Shapeless Crafting](Minecraft-Functions#shapeless-crafting)
- [Stonecutting](Minecraft-Functions#stonecutting)
- [Smithing](Minecraft-Functions#smithing)
- [Add Tag](Minecraft-Functions#add-tag)
- [Alternate](Minecraft-Functions#alternate)


----------
### 📦 Item Utilities

Helper functions for creating JSON objects representing **item inputs and outputs**.

[**View Item Utilities →**](Item-Functions)

Includes:

-   [Item outputs](Item-Functions#-item-outputs)
-   [Item outputs with stack sizes](Item-Functions#-item-outputs)
-   [Item outputs with chances](Item-Functions#-item-outputs)
-   [Item inputs](Item-Functions#-item-inputs)
-   [Item inputs using tags](Item-Functions#-item-inputs)
-   [Mechanical crafting input keys](Item-Functions#-mechanical-crafting-inputs)
    

----------

### 💧 Fluid Utilities

Helper functions for creating JSON objects representing **fluid inputs and outputs**.

[**View Fluid Utilities →**](Fluid-Functions)

Includes:

-   [Fluid inputs](Fluid-Functions#-fluid-inputs)
-   [Fluid outputs](Fluid-Functions#-fluid-outputs)
-   Millibucket-based quantities
    
----------

### 🛠️ Recipe Management Functions

Functions for removing and modifying existing recipes using KubeJS.

[**View Recipe Management Functions →**](Recipe-Management-Functions)

Includes utilities for:

- [Remove Output](Recipe-Management-Functions#remove-output)
- [Remove Input](Recipe-Management-Functions#remove-input)
- [Remove Mod](Recipe-Management-Functions#remove-mod)
- [Remove Type](Recipe-Management-Functions#remove-type)
- [Remove ID](Recipe-Management-Functions#remove-id)
- [Replace Input](Recipe-Management-Functions#replace-input)
- [Replace Output](Recipe-Management-Functions#replace-output)
- [Replace Item](Recipe-Management-Functions#replace-item)
- [Replace Mod Input](Recipe-Management-Functions#replace-mod-input)

----------

## 📚 Quick Start

A typical MustJS recipe can be created using the provided utility functions:

```javascript
ServerEvents.recipes(e => {
    compacting(
        e,
        itemOutput("minecraft:iron_ingot"),
        [
            itemInput("minecraft:iron_nugget"),
            itemInput("minecraft:iron_nugget"),
            itemInput("minecraft:iron_nugget"),
            itemInput("minecraft:iron_nugget"),
            itemInput("minecraft:iron_nugget"),
            itemInput("minecraft:iron_nugget"),
            itemInput("minecraft:iron_nugget"),
            itemInput("minecraft:iron_nugget"),
            itemInput("minecraft:iron_nugget")
        ],
        false
    );
});
```

The utility functions can be combined to create more complex recipes while keeping the recipe definitions simple and readable.

## 🛠️ Designed for KubeJS

MustJS is intended to be used alongside **KubeJS** and provides helper functions specifically designed to simplify recipe creation.

```javascript
ServerEvents.recipes(e => {
  // Your recipes here
});

```

## 📖 Documentation Structure

Section

Description

⚙️ Create Functions

Create processing and crafting recipes

📦 Item Utilities

Item inputs and outputs

💧 Fluid Utilities

Fluid inputs and outputs

----------

> **Tip:** Start with the **Create Functions** section if you want to create a new Create recipe, or check the **Item** and **Fluid Utilities** sections when you need to construct recipe inputs and outputs.