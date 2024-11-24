[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/LightningSpell.java)

```yml
spell-class: ".targeted.LightningSpell"
```



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `false` |
| `location` | `true` |
| `entity_from_location` | `false` |



# Description:

A targeted spell that casts a lightning strike on the targeted block or player.



# Configuration:

**Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `additional-damage` | The amount of damage to deal on the secondary hit that comes with vanilla lightning strikes. | Double | `0` |
| `power-affects-additional-damage` | **Since 4.0 Beta 13.** | Boolean | `true` |
| `zap-pigs` | Whether the bolt should be able to turn pigs into zombie pigmen. | Boolean | `true` |
| `no-damage` | Whether the initial strike should deal damage or not. | Boolean | `false` |
| `check-plugins` | Whether the spell should check damage related plugins. | Boolean | `true` |
| `charge-creepers` | Whether the bolt should be able to charge creepers. | Boolean | `true` |
| `require-entity-target` | Whether to require a target to strike the lightning bolt on, or to target the ground. | Boolean | `false` |



# Example:

```yml
lightning:
    spell-class: ".targeted.LightningSpell"
    name: lightning
    description: Call down lightning.
    cast-item: blaze_rod
    cooldown: 15
    range: 20
    additional-damage: 0
    no-damage: false
    require-entity-target: false
    check-plugins: true
    cost:
        - mana 15
    str-cost: 15 mana
    str-cast-self: You call down lightning.
    str-cast-others: "%a calls down lightning."
    str-no-target: No target found.
```
