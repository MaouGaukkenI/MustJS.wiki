# Applied Energistics 2

Functions for creating **Applied Energistics 2 (AE2)** recipes.

---

## Inscriber

Creates an AE2 inscriber recipe.

* **Machine:** Inscriber.

* **Output:** a single item.

* **Inputs:** bottom, middle, and top ingredients.

* **Mode:** defines the Inscriber operation, such as `inscribe` or `press`.

* **Typical use:** creating printed circuits and processor components.

* **Code:**

```javascript
inscriberPress(
    e,
    itemOutput("ae2:printed_silicon"),
    [
        itemInput("ae2:silicon"),
        itemInput("minecraft:iron_ingot"),
        itemInput("ae2:silicon")
    ],
    "inscribe"
);
```

---

## Transformation

Creates an AE2 transformation recipe.

* **Machine:** world transformation.

* **Output:** a single item.

* **Inputs:** multiple ingredients.

* **Special requirement:** the first input must be `ae2:charged_certus_quartz_crystal`.

* **Typical use:** transforming Certus Quartz, Nether Quartz, and Redstone into Fluix Crystals.

* **Code:**

```javascript
transform(
    e,
    itemOutput("ae2:fluix_crystal"),
    [
        itemInput("ae2:charged_certus_quartz_crystal"),
        itemInput("minecraft:redstone"),
        itemInput("minecraft:quartz")
    ]
);
```

---

## Charger

Creates an AE2 charger recipe.

* **Machine:** Charger.

* **Output:** a single item.

* **Input:** a single ingredient.

* **Typical use:** charging Certus Quartz Crystals.

* **Code:**

```javascript
charger(
    e,
    itemOutput("ae2:charged_certus_quartz_crystal"),
    itemInput("ae2:certus_quartz_crystal")
);
```

---
