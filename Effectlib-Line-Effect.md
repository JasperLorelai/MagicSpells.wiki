[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spelleffects/effecttypes/EffectLibLineEffect.java)

```yml
effect: effectlibline
```



# Description:

Use this when you're using `position: line` or `casterprojectile`.



# Configuration:

* This effect extends its options from the [[Effectlib Effect]].
* **Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Type | Default |
|:-------|:------------|:----:|:-------:|
| `static-origin-location` | Setting it to false makes the line also track the caster's position. | Boolean | `true` |
| `static-target-location` | Setting it to true makes the effect not track the target but just use the targets initial position. | Boolean | `false` |
