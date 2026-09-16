# 📘 Utility Functions for Item JSON

This module provides helper functions for creating JSON objects representing **item inputs** and **item outputs** in recipes or processes.

All functions include basic validation to prevent common errors, such as empty identifiers or invalid values.

## 🔹 Item Outputs

-   **`itemOutput`**  
    Creates a simple JSON object containing a single item.
    
    **Example:**
    

```javascript
itemOutput("minecraft:iron_ingot")
// { "id": "minecraft:iron_ingot" }

```

-   **`itemOutputStack`**  
    Creates a JSON object containing an item with a specified stack size.
    
    **Example:**
    

```javascript
itemOutputStack("minecraft:iron_ingot", 2)
// { "count": 2, "id": "minecraft:iron_ingot" }

```

-   **`itemOutputChance`**  
    Creates a JSON object with an output chance.
    
    **Example:**
    

```javascript
itemOutputChance("minecraft:iron_ingot", 0.5)
// { "chance": 0.5, "id": "minecraft:iron_ingot" }

```

-   **`itemOutputChanceStack`**  
    Creates a JSON object with both an output chance and a quantity.
    
    **Example:**
    

```javascript
itemOutputChanceStack("minecraft:iron_ingot", 0.5, 3)
// { "chance": 0.5, "count": 3, "id": "minecraft:iron_ingot" }

```

## 🔹 Item Inputs

-   **`itemInput`**  
    Creates a JSON object representing a specific item input.
    
    **Example:**
    

```javascript
itemInput("minecraft:iron_ingot")
// { "item": "minecraft:iron_ingot" }

```

-   **`itemInputTag`**  
    Creates a JSON object representing an item input using a tag.
    
    **Example:**
    

```javascript
itemInputTag("minecraft:logs")
// { "tag": "minecraft:logs" }

```

## 🔹 Mechanical Crafting Inputs

-   **`itemInputKey`**  
    Associates a symbol with an item for use in mechanical crafting recipes.
    
    **Example:**
    

```javascript
itemInputKey("A", "minecraft:iron_ingot")
// { "A": { "item": "minecraft:iron_ingot" } }

```

-   **`itemInputTagKey`**  
    Associates a symbol with an item tag for use in mechanical crafting recipes.
    
    **Example:**
    

```javascript
itemInputTagKey("B", "minecraft:logs")
// { "B": { "tag": "minecraft:logs" } }

```

## ✅ Simple Usage Example

```javascript
// Creating a hypothetical recipe
let recipe = {
  input: itemInput("minecraft:iron_ingot"),
  output: itemOutputStack("minecraft:iron_sword", 1)
};

console.log(recipe);
/*
{
  input: { "item": "minecraft:iron_ingot" },
  output: { "count": 1, "id": "minecraft:iron_sword" }
}
*/

```
