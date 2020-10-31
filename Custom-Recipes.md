# Custom Recipes

Custom recipes can be defined in the `general.yml` file or any spell file. The main configuration looks like this:
```yml
recipes:
   randomKey:
       # (Recipe map)
```

### General configuration
| Option | Description |
| ------ | ----------- |
| `type` | Valid types: [`shaped`](#shaped-recipe), [`shapeless`](#shapeless-recipe), and [`furnace`](#cooking-recipe).<br>1.14+: [`smoking`](#cooking-recipe), [`campfire`](#cooking-recipe), [`blasting`](#cooking-recipe), [`stonecutting`](#stonecutter-recipe), and [`smithing`](#smithing-recipe). |
| `result` | Magic Item |
| `quantity` | Quantity of the result. |
| `group` | A string. This can be used to group recipes in the Recipe Book. For example, all dye recipes are grouped. |
| `namespace-key` | This key is what makes the recipe unique from all other recipes. |

#### Shaped Recipe:
| Option | Description |
| ------ | ----------- |
| `shape` | Recipe shape is a string list. Should have 3 string elements, every 3 characters long. It's representing a 3x3 shape. Check below for an example. |
| `ingredients ` | Map of the ingredients. Key-value pair, where the key is a shape character, and value is a material. Unmapped characters usually represent air. |

**Example:**
```yml
shape:
    - "I#I"
    - "III"
    - "III"
ingredients:
    I: iron_ingot
```

#### Shapeless Recipe:
| Option | Description |
| ------ | ----------- |
| `ingredients` | A string list of materials. |

#### Cooking Recipe:
This represents `smoking`, `campfire` and `blasting` recipes.
| Option | Description |
| ------ | ----------- |
| `ingredient` | A material. |
| `experience` | Number of experience score to reward. |
| `cooking-time` | Server ticks duration. |

#### Stonecutter Recipe:
| Option | Description |
| ------ | ----------- |
| `ingredient` | A material. |

#### Smithing Recipe:
| Option | Description |
| ------ | ----------- |
| `base` | A material. |
| `addition` | A material. |