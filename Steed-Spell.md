[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/instant/SteedSpell.java)

```yml
spell-class: ".instant.SteedSpell"
```



# [Spell Effect Positions](Spell-Effects#effect-positions):

* `disabled` - Plays the effect at the caster's location when they dismount.



# Description:

Summons a rideable entity.



# Configuration:

**Since Beta 13** some of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `type` | [Entity Type](Other-Data-Types#entity-type) | String | `"horse"` | `true` |
| `gravity` | Whether gravity should be applied to the entity. | Boolean | `true` | `true` |
| `has-chest` | Whether mobs with chests should spawn with them. | Boolean | `false` | `true` |
| `jump-strength` | Jump strength for horses. | Double | `1` | `true` |
| `color` | [Horse Color](https://jd.papermc.io/paper/1.20/org/bukkit/entity/Horse.Color.html#enum-constant-summary) | String |  | `true` |
| `style` | [Horse Style](https://jd.papermc.io/paper/1.20/org/bukkit/entity/Horse.Style.html#enum-constant-summary) | String |  | `true` |
| `armor` | Armor of the horse defined as a [magic item in string format](Cast-Items). | String |  | `false` |
| `str-invalid-type` | Message sent to the caster when the `type` is not an [Entity Type](https://jd.papermc.io/paper/1.20/org/bukkit/entity/EntityType.html#enum-constant-summary). | [Rich Text](Expression#rich-text) | `"Invalid entity type."` | `true` |
| `str-already-mounted` | Message sent to the caster when they try to use this spell while riding an entity. | [Rich Text](Expression#rich-text) | `"You are already mounted!"` | `true` |
| `spell-on-spawn` | [Sub-spell](Spell-chaining#sub-spells) which is cast on spawn with the entity or its location as the target if applicable. | String |  | `false` |



# Example:

```yml
steed1:
    spell-class: ".instant.SteedSpell"
    gravity: true
    type: mule
    color: black
    style: none
    has-chest: true
    jump-strength: 0.3
```
