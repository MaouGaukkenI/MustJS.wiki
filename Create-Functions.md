
## Compacting

Creates a compacting recipe.

- **Machine:** mechanical press and basin, optional blaze burner.

- **Output:** a single item or block.

- **Inputs:** multiple ingredients (items or fluids).

- **Heat:** may require heated, superheated, or no heat.

- **Typical use:** turning nuggets into ingots.
---
## Crushing

Creates a crushing recipe.


- **Machine:**  crushing wheels.

-   **Output:** multiple items, optional chance.
    
-   **Input:** a single ingredient.
    
-   **Time:** defined in ticks.
    
-   **Typical use:** `cobblestone → gravel`.
---
## Cutting

Creates a cutting recipe.

- **Machine:** mechanical saw.

-   **Output:** a single item.
    
-   **Input:** a single ingredient.
    
-   **Time:** defined in ticks.
    
-   **Typical use:** `logs → planks`.
---
## Deploying

Creates a deploying recipe.

- **Machine:** deployer.

-   **Output:** a single item.
    
-   **Base:** item to be modified.
    
-   **Held:** item held by the deployer.
    
-   **Keep:** defines if the held item is consumed or kept.

-   **Typical use:** `andesite alloy(held) + log(base) → andesite casing`.
---
## Emptying

Creates an emptying recipe.

- **Machine:** item drain.

-   **Output:** item + fluid.
    
-   **Input:** item containing fluid.
    
-   **Typical use:** `water bucket → empty bucket + water`.
---
## Filling

Creates a filling recipe.

- **Machine:** spout.

-   **Output:** filled item.
    
-   **Input:** container.
    
-   **Fluid:** liquid used in the process.
    
-   **Typical use:** `glass bottle + honey → honey bottle`.
---
## Haunting

Creates a haunting recipe.

- **Machine:** encased fan, with a soul fire catalyst.

-   **Output:** multiple items, optional chance.
    
-   **Input:** a single ingredient.
    
-   **Typical use:** `sand → soul sand`.
---
## Item Application

Creates an item application recipe.

- **Machine:** player hand.

-   **Output:** resulting item or block.
    
-   **Input:** base block + applied item.
    
-   **Typical use:** `andesite alloy applied to log → andesite casing`.
---
## Mechanical Crafting

Creates a mechanical crafting recipe.

- **Machine:** mechanical crafter.

-   **Output:** item or tool.
    
-   **Inputs:** mapping of symbols to ingredients.
    
-   **Pattern:** grid of strings representing the recipe.
    
-   **Typical use:** advanced crafting of tools or machines.
---
## Milling

Creates a milling recipe.

- **Machine:** millstone.

-   **Output:** multiple items, optional chance.
    
-   **Input:** a single ingredient.
    
-   **Time:** defined in ticks.
    
-   **Typical use:** `wheat → flour`.
---
## Mixing

Creates a mixing recipe.

- **Machine:** mechanical mixer and basin, optional blaze burner.

-   **Output:** multiple items.
    
-   **Inputs:** list of ingredients (items or fluids).
    
-   **Heat:** may require `heated`, `superheated`, or none.
    
-   **Typical use:** `wheat + cocoa → cookies`.
---
## Pressing

Creates a pressing recipe.

- **Machine:** mechanical press and depot.

-   **Output:** single item.
    
-   **Input:** a single ingredient.
    
-   **Typical use:** `ingot → metal plate`.
---
## Polishing

Creates a sandpaper polishing recipe.

- **Machine:** player hand or deployer with sandpaper.

-   **Output:** single item.
    
-   **Input:** a single ingredient.
    
-   **Typical use:** `rose quartz → polished rose quartz`.
---
## Splashing

Creates a splashing recipe.

- **Machine:** encased fan with water catalyst.

-   **Output:** multiple items, optional chance.
    
-   **Input:** a single ingredient.
    
-   **Typical use:** `sand → clay balls`.
---
## Sequenced Assembly

Creates a sequenced assembly recipe.

- **Machines:** mechanical press, deployer, mechanical saw, spout.(Use only those that fit your process.)

-   **Output:** final item.
    
-   **Input:** base item.
    
-   **Transitional:** intermediate item that persists.
    
-   **Loops:** number of sequence repetitions.
    
-   **Processes:** list of steps (cutting, deploying, pressing, etc.).
