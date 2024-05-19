[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/ScoreboardDataSpell.java)

```yml
spell-class: ".targeted.ScoreboardDataSpell"
```

> [!IMPORTANT]
> **Since 4.0 Beta 13** you can use [PlaceholderAPI](https://placeholderapi.com/) and its [**Scoreboard Objectives** expansion](https://www.spigotmc.org/resources/placeholderapi-scoreboard-objectives-placeholder.48236/) in combination with our [`%papi` placeholder](Expression#placeholders) to reference the objective score directly instead of storing it in a variable first.
>
> Example: `%papi:objective_score_{<objective>}%`



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

Stores the objective's score for the entity inside the passed variable.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [string](Expression#string) expressions.

| Option | Description |
|:-------|:------------|
| `variable-name` | Name of the variable to store the score to. |
| `objective-name` | Objective to store in the variable. |
