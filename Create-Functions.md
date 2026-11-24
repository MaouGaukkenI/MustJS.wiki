
## Compacting

Creates a compacting recipe.

- **Machine:** mechanical press and basin, optional blaze burner.

- **Output:** a single item or block.

- **Inputs:** multiple ingredients (items or fluids).

- **Heat:** may require heated, superheated, or no heat.

- **Typical use:** turning nuggets into ingots.

- **Code:**
```javascript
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
```
---
## Crushing

Creates a crushing recipe.


- **Machine:**  crushing wheels.

-   **Output:** multiple items, optional chance.
    
-   **Input:** a single ingredient.
    
-   **Time:** defined in ticks.
    
-   **Typical use:** `cobblestone → gravel`.

-   **Code:**
    

```javascript
crushing(
e,
	[
		itemOutput("minecraft:gravel"),
		itemOutputChance("minecraft:flint", 0.25)
	],
	itemInput("minecraft:cobblestone"),
	200
);
```
---
## Cutting

Creates a cutting recipe.

- **Machine:** mechanical saw.

-   **Output:** a single item.
    
-   **Input:** a single ingredient.
    
-   **Time:** defined in ticks.
    
-   **Typical use:** `logs → planks`.

-   **Code:**
    

```javascript
cutting(
	e,
	itemOutput("minecraft:oak_planks"),
	itemInput("minecraft:oak_log"),
	100
);
```
---
## Deploying

Creates a deploying recipe.

- **Machine:** deployer.

-   **Output:** a single item.
    
-   **Base:** item to be modified.
    
-   **Held:** item held by the deployer.
    
-   **Keep:** defines if the held item is consumed or kept.

-   **Typical use:** `andesite alloy(held) + log(base) → andesite casing`.

-   **Code:**

```javascript
deploying(
	e,
	itemOutput("minecraft:iron_door"),
	itemInput("minecraft:iron_ingot"),
	itemInput("minecraft:stick"),
	true
);
```
---
## Emptying

Creates an emptying recipe.

- **Machine:** item drain.

-   **Output:** item + fluid.
    
-   **Input:** item containing fluid.
    
-   **Typical use:** `water bucket → empty bucket + water`.

-   **Code:**
    

```javascript
emptying(
	e,
	itemOutput("minecraft:bucket"),
	fluidOutput("minecraft:water", 1000),
	itemInput("minecraft:water_bucket")
);
```
---
## Filling

Creates a filling recipe.

- **Machine:** spout.

-   **Output:** filled item.
    
-   **Input:** container.
    
-   **Fluid:** liquid used in the process.
    
-   **Typical use:** `glass bottle + honey → honey bottle`.

-   **Code:**
    

```javascript
filling(
	e,
	itemOutput("minecraft:honey_bottle"),
	itemInput("minecraft:glass_bottle"),
	fluidInput("create:honey", 250)
);
```
---
## Haunting

Creates a haunting recipe.

- **Machine:** encased fan, with a soul fire catalyst.

-   **Output:** multiple items, optional chance.
    
-   **Input:** a single ingredient.
    
-   **Typical use:** `sand → soul sand`.

-   **Code:**
    

```javascript
haunting(
	e,
	[itemOutput("minecraft:soul_sand")],
	itemInput("minecraft:sand")
);
```
---
## Item Application

Creates an item application recipe.

- **Machine:** player hand.

-   **Output:** resulting item or block.
    
-   **Input:** base block + applied item.
    
-   **Typical use:** `andesite alloy applied to log → andesite casing`.

-   **Code:**
    

```javascript
item_application(
	e,
	itemOutput("minecraft:grass_block"),
	itemInput("minecraft:dirt"),
	itemInput("minecraft:wheat_seeds")
);
```
---
## Mechanical Crafting

Creates a mechanical crafting recipe.

- **Machine:** mechanical crafter.

-   **Output:** item or tool.
    
-   **Inputs:** mapping of symbols to ingredients.
    
-   **Pattern:** grid of strings representing the recipe.
    
-   **Typical use:** advanced crafting of tools or machines.

-   **Code:**
    

```javascript
mechanical_crafting(
	e,
	itemOutputStack("minecraft:diamond_pickaxe", 1),
	Object.assign(
		{},
		itemInputKey("A", "minecraft:diamond"),
		itemInputTagKey("B", "c:rods/wooden")
	),
	[
		"AAA",
		" B ",
		" B "
	]
)
```
---
## Milling

Creates a milling recipe.

- **Machine:** millstone.

-   **Output:** multiple items, optional chance.
    
-   **Input:** a single ingredient.
    
-   **Time:** defined in ticks.
    
-   **Typical use:** `wheat → flour`.

-   **Code:**
    

```javascript
milling(
	e,
	[
		itemOutputStack("create:wheat_flour", 4),
		itemOutputChanceStack("create:wheat_flour", 0.2, 2)
	],
	itemInput("minecraft:wheat"),
	200
);
```
---
## Mixing

Creates a mixing recipe.

- **Machine:** mechanical mixer and basin, optional blaze burner.

-   **Output:** multiple items.
    
-   **Inputs:** list of ingredients (items or fluids).
    
-   **Heat:** may require `heated`, `superheated`, or none.
    
-   **Typical use:** `wheat + cocoa → cookies`.

-   **Code:**
    

```javascript
mixing(
	e,
	[itemOutputStack("minecraft:cookie", 8)],
	[
		itemInput("minecraft:wheat"),
		itemInput("minecraft:cocoa_beans")
	],
	"heated"
);
```
---
## Pressing

Creates a pressing recipe.

- **Machine:** mechanical press and depot.

-   **Output:** single item.
    
-   **Input:** a single ingredient.
    
-   **Typical use:** `ingot → metal plate`.

-   **Code:**
    

```javascript
pressing(
        e,
        itemOutput("create:iron_sheet"),
        itemInput("minecraft:iron_ingot")
    );
```
---
## Polishing

Creates a sandpaper polishing recipe.

- **Machine:** player hand or deployer with sandpaper.

-   **Output:** single item.
    
-   **Input:** a single ingredient.
    
-   **Typical use:** `rose quartz → polished rose quartz`.

-   **Code:**
    

```javascript
polishing(
        e,
        itemOutput("create:polished_rose_quartz"),
        itemInput("create:rose_quartz")
    );
```
---
## Splashing

Creates a splashing recipe.

- **Machine:** encased fan with water catalyst.

-   **Output:** multiple items, optional chance.
    
-   **Input:** a single ingredient.
    
-   **Typical use:** `sand → clay balls`.

-   **Code:**
    

```javascript
splashing(
	e,
	[itemOutputStack("minecraft:clay_ball", 4)],
	itemInput("minecraft:sand")
);
```
---
## Sequenced Assembly

Creates a sequenced assembly recipe.

- **Machines:** mechanical press, deployer, mechanical saw, spout.(Use only those that fit your process.)

-   **Output:** final item.
    
-   **Input:** base item.
    
-   **Transitional:** intermediate item that persists.
    
-   **Loops:** number of sequence repetitions.
    
-   **Processes:** list of steps (cutting, deploying, pressing, etc.).

-   **Code:**
    

```javascript
const transitionaPrecision = "create:incomplete_precision_mechanism"
sequenced_assembly(
	e,
	[itemOutputStack("create:precision_mechanism", 1)],
	itemInput("create:golden_sheet"),
	itemOutput(transitionaPrecision),
	5,
	[
		cuttingS(itemOutput(transitionaPrecision), itemInput(transitionaPrecision), 200),
	    deployingS(itemOutput(transitionaPrecision), itemInput(transitionaPrecision), itemInput("minecraft:redstone"), false),
	    pressingS(itemOutput(transitionaPrecision), itemInput(transitionaPrecision))
	]
);
```