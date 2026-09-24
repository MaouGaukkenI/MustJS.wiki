<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📘 MustJS</h1><p><strong>MustJS</strong> is a utility library designed to simplify the creation of <strong>Create recipes and recipe-related JSON objects</strong> using KubeJS.</p><p>Instead of manually writing complex recipe structures, MustJS provides simple helper functions for creating recipes involving <strong>items, fluids, and Create processing systems</strong>.</p><h2>🚀 Documentation</h2><p>Explore the available utilities and functions below.</p><h3>⚙️ Create Functions</h3><p>Functions for creating recipes using machines and processes from <strong>Create</strong>.</p><p><a href="https://chatgpt.com/c/Create-Functions"><strong>View Create Functions →</strong></a></p><p>Includes utilities for:</p><ul><li><p><a href="https://chatgpt.com/c/Create-Functions#compacting">Compacting</a></p></li><li><p><a href="https://chatgpt.com/c/Create-Functions#crushing">Crushing</a></p></li><li><p><a href="https://chatgpt.com/c/Create-Functions#cutting">Cutting</a></p></li><li><p><a href="https://chatgpt.com/c/Create-Functions#deploying">Deploying</a></p></li><li><p><a href="https://chatgpt.com/c/Create-Functions#emptying">Emptying</a></p></li><li><p><a href="https://chatgpt.com/c/Create-Functions#filling">Filling</a></p></li><li><p><a href="https://chatgpt.com/c/Create-Functions#haunting">Haunting</a></p></li><li><p><a href="https://chatgpt.com/c/Create-Functions#item-application">Item Application</a></p></li><li><p><a href="https://chatgpt.com/c/Create-Functions#mechanical-crafting">Mechanical Crafting</a></p></li><li><p><a href="https://chatgpt.com/c/Create-Functions#milling">Milling</a></p></li><li><p><a href="https://chatgpt.com/c/Create-Functions#mixing">Mixing</a></p></li><li><p><a href="https://chatgpt.com/c/Create-Functions#pressing">Pressing</a></p></li><li><p><a href="https://chatgpt.com/c/Create-Functions#polishing">Polishing</a></p></li><li><p><a href="https://chatgpt.com/c/Create-Functions#splashing">Splashing</a></p></li><li><p><a href="https://chatgpt.com/c/Create-Functions#sequenced-assembly">Sequenced Assembly</a></p></li></ul><hr><h3>🔷 Applied Energistics 2 Functions</h3><p>Functions for creating recipes using systems and machines from <strong>Applied Energistics 2 (AE2)</strong>.</p><p><a href="https://chatgpt.com/c/AE2-Functions"><strong>View AE2 Functions →</strong></a></p><p>Includes utilities for:</p><ul><li><p><a href="https://chatgpt.com/c/AE2-Functions#inscriber">Inscriber</a></p></li><li><p><a href="https://chatgpt.com/c/AE2-Functions#transformation">Transformation</a></p></li><li><p><a href="https://chatgpt.com/c/AE2-Functions#charger">Charger</a></p></li></ul><hr><h3>📦 Item Utilities</h3><p>Helper functions for creating JSON objects representing <strong>item inputs and outputs</strong>.</p><p><a href="https://chatgpt.com/c/Item-Functions"><strong>View Item Utilities →</strong></a></p><p>Includes:</p><ul><li><p><a href="https://chatgpt.com/c/Item-Functions#-item-outputs">Item outputs</a></p></li><li><p><a href="https://chatgpt.com/c/Item-Functions#-item-outputs">Item outputs with stack sizes</a></p></li><li><p><a href="https://chatgpt.com/c/Item-Functions#-item-outputs">Item outputs with chances</a></p></li><li><p><a href="https://chatgpt.com/c/Item-Functions#-item-inputs">Item inputs</a></p></li><li><p><a href="https://chatgpt.com/c/Item-Functions#-item-inputs">Item inputs using tags</a></p></li><li><p><a href="https://chatgpt.com/c/Item-Functions#-mechanical-crafting-inputs">Mechanical crafting input keys</a></p></li></ul><hr><h3>💧 Fluid Utilities</h3><p>Helper functions for creating JSON objects representing <strong>fluid inputs and outputs</strong>.</p><p><a href="https://chatgpt.com/c/Fluid-Functions"><strong>View Fluid Utilities →</strong></a></p><p>Includes:</p><ul><li><p><a href="https://chatgpt.com/c/Fluid-Functions#-fluid-inputs">Fluid inputs</a></p></li><li><p><a href="https://chatgpt.com/c/Fluid-Functions#-fluid-outputs">Fluid outputs</a></p></li><li><p>Millibucket-based quantities</p></li></ul><hr><h2>📚 Quick Start</h2><p>A typical MustJS recipe can be created using the provided utility functions:</p><pre><code class="language-javascript">compacting(
  itemOutput("minecraft:iron_ingot"),
  [
    itemInput("minecraft:iron_nugget"),
    itemInput("minecraft:iron_nugget"),
    itemInput("minecraft:iron_nugget")
  ],
  "heated"
);
</code></pre><p>The utility functions can be combined to create more complex recipes while keeping the recipe definitions simple and readable.</p><h2>🛠️ Designed for KubeJS</h2><p>MustJS is intended to be used alongside <strong>KubeJS</strong> and provides helper functions specifically designed to simplify recipe creation.</p><pre><code class="language-javascript">ServerEvents.recipes(e =&gt; {
  // Your recipes here
});
</code></pre><h2>📖 Documentation Structure</h2>
Section | Description
-- | --
⚙️ Create Functions | Create processing and crafting recipes
🔷 AE2 Functions | Applied Energistics 2 recipe creation
📦 Item Utilities | Item inputs and outputs
💧 Fluid Utilities | Fluid inputs and outputs

<hr><blockquote><p><strong>Tip:</strong> Start with the <strong>Create Functions</strong> section if you want to create a new Create recipe, check <strong>AE2 Functions</strong> for Applied Energistics 2 recipes, or use the <strong>Item</strong> and <strong>Fluid Utilities</strong> when you need to construct recipe inputs and outputs.</p></blockquote></body></html><!--EndFragment-->
</body>
</html># 📘 MustJS

**MustJS** is a utility library designed to simplify the creation of **Create recipes and recipe-related JSON objects** using KubeJS.

Instead of manually writing complex recipe structures, MustJS provides simple helper functions for creating recipes involving **items, fluids, and Create processing systems**.

## 🚀 Documentation

Explore the available utilities and functions below.

### ⚙️ Create Functions

Functions for creating recipes using machines and processes from **Create**.

[**[View Create Functions →](https://chatgpt.com/c/Create-Functions)**](Create-Functions)

Includes utilities for:

* [[Compacting](https://chatgpt.com/c/Create-Functions#compacting)](Create-Functions#compacting)
* [[Crushing](https://chatgpt.com/c/Create-Functions#crushing)](Create-Functions#crushing)
* [[Cutting](https://chatgpt.com/c/Create-Functions#cutting)](Create-Functions#cutting)
* [[Deploying](https://chatgpt.com/c/Create-Functions#deploying)](Create-Functions#deploying)
* [[Emptying](https://chatgpt.com/c/Create-Functions#emptying)](Create-Functions#emptying)
* [[Filling](https://chatgpt.com/c/Create-Functions#filling)](Create-Functions#filling)
* [[Haunting](https://chatgpt.com/c/Create-Functions#haunting)](Create-Functions#haunting)
* [[Item Application](https://chatgpt.com/c/Create-Functions#item-application)](Create-Functions#item-application)
* [[Mechanical Crafting](https://chatgpt.com/c/Create-Functions#mechanical-crafting)](Create-Functions#mechanical-crafting)
* [[Milling](https://chatgpt.com/c/Create-Functions#milling)](Create-Functions#milling)
* [[Mixing](https://chatgpt.com/c/Create-Functions#mixing)](Create-Functions#mixing)
* [[Pressing](https://chatgpt.com/c/Create-Functions#pressing)](Create-Functions#pressing)
* [[Polishing](https://chatgpt.com/c/Create-Functions#polishing)](Create-Functions#polishing)
* [[Splashing](https://chatgpt.com/c/Create-Functions#splashing)](Create-Functions#splashing)
* [[Sequenced Assembly](https://chatgpt.com/c/Create-Functions#sequenced-assembly)](Create-Functions#sequenced-assembly)

---

### 🔷 Applied Energistics 2 Functions

Functions for creating recipes using systems and machines from **Applied Energistics 2 (AE2)**.

[**[View AE2 Functions →](https://chatgpt.com/c/AE2-Functions)**](AE2-Functions)

Includes utilities for:

* [[Inscriber](https://chatgpt.com/c/AE2-Functions#inscriber)](AE2-Functions#inscriber)
* [[Transformation](https://chatgpt.com/c/AE2-Functions#transformation)](AE2-Functions#transformation)
* [[Charger](https://chatgpt.com/c/AE2-Functions#charger)](AE2-Functions#charger)

---

### 📦 Item Utilities

Helper functions for creating JSON objects representing **item inputs and outputs**.

[**[View Item Utilities →](https://chatgpt.com/c/Item-Functions)**](Item-Functions)

Includes:

* [[Item outputs](https://chatgpt.com/c/Item-Functions#-item-outputs)](Item-Functions#-item-outputs)
* [[Item outputs with stack sizes](https://chatgpt.com/c/Item-Functions#-item-outputs)](Item-Functions#-item-outputs)
* [[Item outputs with chances](https://chatgpt.com/c/Item-Functions#-item-outputs)](Item-Functions#-item-outputs)
* [[Item inputs](https://chatgpt.com/c/Item-Functions#-item-inputs)](Item-Functions#-item-inputs)
* [[Item inputs using tags](https://chatgpt.com/c/Item-Functions#-item-inputs)](Item-Functions#-item-inputs)
* [[Mechanical crafting input keys](https://chatgpt.com/c/Item-Functions#-mechanical-crafting-inputs)](Item-Functions#-mechanical-crafting-inputs)

---

### 💧 Fluid Utilities

Helper functions for creating JSON objects representing **fluid inputs and outputs**.

[**[View Fluid Utilities →](https://chatgpt.com/c/Fluid-Functions)**](Fluid-Functions)

Includes:

* [[Fluid inputs](https://chatgpt.com/c/Fluid-Functions#-fluid-inputs)](Fluid-Functions#-fluid-inputs)
* [[Fluid outputs](https://chatgpt.com/c/Fluid-Functions#-fluid-outputs)](Fluid-Functions#-fluid-outputs)
* Millibucket-based quantities

---

## 📚 Quick Start

A typical MustJS recipe can be created using the provided utility functions:

```javascript
compacting(
  itemOutput("minecraft:iron_ingot"),
  [
    itemInput("minecraft:iron_nugget"),
    itemInput("minecraft:iron_nugget"),
    itemInput("minecraft:iron_nugget")
  ],
  "heated"
);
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

| Section             | Description                            |
| ------------------- | -------------------------------------- |
| ⚙️ Create Functions | Create processing and crafting recipes |
| 🔷 AE2 Functions    | Applied Energistics 2 recipe creation  |
| 📦 Item Utilities   | Item inputs and outputs                |
| 💧 Fluid Utilities  | Fluid inputs and outputs               |

---

> **Tip:** Start with the **Create Functions** section if you want to create a new Create recipe, check **AE2 Functions** for Applied Energistics 2 recipes, or use the **Item** and **Fluid Utilities** when you need to construct recipe inputs and outputs.