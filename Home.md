

# 📘 MustJS

**MustJS** is a utility library designed to simplify the creation of **Create recipes and recipe-related JSON objects** using KubeJS.

Instead of manually writing complex recipe structures, MustJS provides simple helper functions for creating recipes involving **items, fluids, and Create processing systems**.

## 🚀 Documentation

Explore the available utilities and functions below.

### ⚙️ Create Functions

Functions for creating recipes using machines and processes from **Create**.

[**View Create Functions →**](Create-Functions)

Includes utilities for:

- [Compacting](Create-Functions#Compacting)
    
- [Crushing](Create-Functions#Crushing)
    
- [Cutting](Create-Functions#Cutting)
    
- [Deploying](Create-Functions#Deployng)
    
- [Emptying](Create-Functions#Emptying)
    
- [Filling](Create-Functions#Filling)
    
- [Haunting](Create-Functions#Haunting)
    
- [Item Application](Create-Functions#Item Application)
    
- [Mechanical Crafting](Create-Functions#Mechanical Crafting)
    
- [Milling](Create-Functions#Milling)
    
- [Mixing](Create-Functions#Mixing)
    
- [Pressing](Create-Functions#Pressing)
    
- [Polishing](Create-Functions#Polishing)
    
- [Splashing](Create-Functions#Splashing)
    
- [Sequenced Assembly](Create-Functions#Sequenced Assembly)
    

----------

### 📦 Item Utilities

Helper functions for creating JSON objects representing **item inputs and outputs**.

**View Item Utilities →**

Includes:

-   Item outputs
    
-   Item outputs with stack sizes
    
-   Item outputs with chances
    
-   Item inputs
    
-   Item inputs using tags
    
-   Mechanical crafting input keys
    

----------

### 💧 Fluid Utilities

Helper functions for creating JSON objects representing **fluid inputs and outputs**.

**View Fluid Utilities →**

Includes:

-   Fluid inputs
    
-   Fluid outputs
    
-   Millibucket-based quantities
    

----------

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
ServerEvents.recipes(event => {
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
