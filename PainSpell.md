[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/PainSpell.java)

```yml
spell-class: ".targeted.PainSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

Damage spell that deals direct damage to the target.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `spell-damage-type` | This is a custom damage type which can be used together with the [`ResistSpell`](ResistSpell). It's very optional. | String |  |
| ~~`damage-type`~~ | Defines the [damage cause](https://jasperlorelai.eu/paperdocs/-/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html) of this spell. **Since 4.0 Beta 17** this option [has been deprecated](Deprecations#targetedpainspell-damage-type). | String | `"entity_attack"` |
| `damage` | Defines how much damage should be dealt to. | Float | `4` |
| `power-affects-damage` | **Since 4.0 Beta 13.** | Boolean | `true` |
| `ignore-armor` | Whether or not the spell should ignore armor that the target is wearing, ignores resistance. | Boolean | `false` |
| `check-plugins` | Alert all plugins that this damage happened, allowing them to modify the event. | Boolean | `true` |
| `avoid-damage-modification` | Defines if other plugins may modify the damage amount. | Boolean | `true` |
| `try-avoiding-anticheat-plugins` | Bypasses Anti-Cheat if necessary. | Boolean | `false` |



# Example:

```yaml
pain:
    spell-class: ".targeted.PainSpell"
    name: pain
    spell-icon: bone
    description: Cause your enemy pain.
    cast-item: blaze_rod
    cooldown: 5
    damage: 4
    range: 15
    ignore-armor: false
    can-target: players,monsters
    check-plugins: true
    cost:
        - mana 10
        - health 1
    str-cost: 10 mana and a half heart
    str-no-target: No target found.
```
