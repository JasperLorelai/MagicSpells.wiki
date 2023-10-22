[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/SpawnEntitySpell.java)

```yml
spell-class: ".targeted.SpawnEntitySpell"
```

# Description:

Targeted Spell. Spawns an entity at the targeted location.

# Configuration Options:

| Option | Description | Default Value |
|---|---|---|
| `entity` | [[Entity Data]] config section. | - |
| `main-hand` | Item in the main hand. | air |
| `off-hand` | Item in off-hand. | air |
| `helmet` | Helmet. | air |
| `chestplate` | Chestplate. | air |
| `leggings` | Leggings. | air |
| `boots` | Boots. | air |
| `main-hand-drop-chance` | Chance of dropping an item in the main hand. | 0 |
| `off-hand-drop-chance` | Chance of dropping an item in off-hand. | 0 |
| `helmet-drop-chance` | Chance of dropping helmet. | 0 |
| `chestplate-drop-chance` | Chance of dropping chestplate. | 0 |
| `leggings-drop-chance` | Chance of dropping leggings. | 0 |
| `boots-drop-chance` | Chance of dropping boots. | 0 |
| `y-offset` | Modifies mob's spawn height location | 0.1 |
| `duration` | Duration of the mob (in ticks). | 0 |
| `fire-ticks` | Amount of fire ticks applied to the mob | 0 |
| `target-interval` | Interval between targeting. | -1 |
| `target-range` | Target range. | 20 |
| `retarget-range` | Retarget range. | 50 |
| `location` | Location where the mob should be spawned (`focus`, `target`, `caster`, `random`, `casteroffset:y`), random will spawn the mob randomly in a radius (radius determined by spell power) | target |
| `nameplate-text` | Name above the mob | "" |
| `no-ai` | Should the mob spawn with no ai? | false |
| `gravity` | Should the mob use gravity? | true |
| `remove-ai` | Should the mob's ai be removed on spawn? | false |
| `invulnerable` | **Since Beta 13.** When true, makes the entity invulnerable to all kinds of damage. | false |
| `remove-mob` | Removes some of the mob's mechanics when it dies (set it to true if you don't know what you're doing) | true |
| `use-caster-name` | Should the mob use the caster's name? | false |
| `center-location` | **Since Beta 13.** Centers the spawn location for the entity. | true |
| `add-look-at-player-ai` | Should the mob constantly look at players? Requires `remove-ai`. | false |
| `allow-spawn-in-midair` | Can the mob spawn in midair? | false |
| `nameplate-formatting` | Allow nameplate formatting? | false |
| `cancel-attack` | **Since Beta 13.** Determines whether or not the attacks done by a spawned entity are canceled when `attack-spell` is specified. | true |
| `attack-spell` | [Sub-spell](Spell-chaining#sub-spells) which is casted when the mob attacks. | "" |
| `spell-on-spawn` | [Sub-spell](Spell-chaining#sub-spells) which is cast on spawn with the entity or its location as the target if applicable. |  |  
| `attributes` | [Attribute list](Other-Data-Types#attributes) for the mob. |  |
| `potion-effects` | Potion effect list for the mob |  |

# Example:

```yaml
Summon-Wolf:
    spell-class: ".targeted.SpawnEntitySpell"
    name: Summon-Wolf
    cooldown: 60
    location: caster
    entity:
        entity: wolf
        tamed: true
        color: blue
```
