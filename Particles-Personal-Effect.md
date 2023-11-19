[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spelleffects/effecttypes/ParticlesPersonalEffect.java)

```yml
effect: particlespersonal
```



# Description:

Plays a particle effect only on a select target.



# Configuration:

Extends configuration from the [[Particles Effect]]. **Since Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

| Option | Description | Default Value |
|--------|-------------|---------------|
| `target` | Can be: `caster`, `target`, or `position`. | `position` |
