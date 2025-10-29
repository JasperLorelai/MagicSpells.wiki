[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/MobGoalEditSpell.java)

```yml
spell-class: ".targeted.MobGoalEditSpell"
```

> [!WARNING]
> Introduced in **4.0 Beta 14**.



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

You can add Vanilla mob goals too by using the [Antigone plugin addon](https://jasperlorelai.eu/antigone).

Custom goals are removed from entities during server restart and sometimes during chunk unload (where the entity is). At the moment to have persistent goals you have to apply them along with a `TagEntitySpell`, then on the `magicspellsloading` passive trigger target all entities with an AOE spell with `ignore-radius`, filtering for entities with the applied tag, and target them with the same `MobGoalEditSpell` spell to re-apply goals.



# Configuration:

**Since 4.0 Beta 13** `remove-all` supports dynamic values through [string](Expression#string) expressions.

Options:
| Option | Description | Type |
|:-------|:------------|:----:|
| `remove-all` |  | Boolean, `false` by default |
| `remove-types` | | List of [GoalType](https://jasperlorelai.eu/paperdocs/-/com/destroystokyo/paper/entity/ai/GoalType.html) |
| `remove-vanilla` | While you could use `remove` with the appropriate [namespaced key](https://minecraft.wiki/w/Resource_location) (`minecraft:...`), the key sometimes differs from the VanillaGoal field name. This option also throws errors on invalid VanillaGoals listed - goals are often removed or renamed between minecraft versions. | List of [VanillaGoal](https://jasperlorelai.eu/paperdocs/-/com/destroystokyo/paper/entity/ai/VanillaGoal.html) |
| `remove` | `magicspells` is the default namespace if left unspecified. | List of [Namespaced Keys](https://minecraft.wiki/w/Resource_location) |
| `add` | List of configuration sections to configure a custom goal to be added. Each should have a `goal` to specify the custom goal to add, an optional `priority` option (Integer, `0` by default), and a `data` configuration section to pass possibly required additional data to a goal. | List of configuration sections |



# Example:

```yml
follow_me:
    spell-class: ".targeted.MobGoalEditSpell"
    always-granted: true
    cast-item: stick
    add:
      - goal: path_to
        priority: 1
        data:
            position:
                x: "%var:meta_location_x%"
                y: "%var:meta_location_y%"
                z: "%var:meta_location_z%"
```



# Built-in custom goal `data`:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.


## `look_at_entity_type`:

Due to default values, `data` in this goal isn't required.

| Option | Type | Default |
|:-------|:----:|:-------:|
| `range` | Float | `10` |
| `chance` | Float in interval `[0, 100]` | `100` |
| `only-horizontal` | Boolean | `false` |
| `type` | [Entity Type](https://jasperlorelai.eu/paperdocs/-/org/bukkit/entity/EntityType.html) | `player` |


## `path_to`:

In this goal `data` is required because `position` is required.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `speed` | Walk speed. | Double | **Before 4.0 Beta 18:** `0.2`<br>**Since 4.0 Beta 18:** `1` |
| `position` | Position in the same world as the entity, hence a vector. | [Vector](Other-Data-Types#vector) |  |
| `distance-allowed` | Distance above which to activate the goal. | Double | `1` |
