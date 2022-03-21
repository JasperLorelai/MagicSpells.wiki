# **SpawnMonsterSpell**

### Description:

Targeted Spell. Spawns a mob at the targeted location.

### Configuration Options:

| Option | Description | Default Value |
|---|---|---|
| `entity-type` | Type of the spawned mob. | wolf |
| `holding` | Item in hand. | air |
| `helmet` | Helmet. | air |
| `chestplate` | Chestplate. | air |
| `leggings` | Leggings. | air |
| `boots` | Boots. | air |
| `holding-drop-chance` | Chance of dropping item in hand. | 0 |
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
| `location` | Location where the mob should be spawned (focus, target, caster, random, casteroffset:y), random will spawn the mob in randomly in a radius (radius determined by spell power) | target |
| `nameplate-text` | Name above the mob | "" |
| `baby` | Should it spawn a baby version of the mob? | false |
| `no-ai` | Should the mob spawn with no ai? | false |
| `tamed` | Should it spawn a tamed version of the mob? | false |
| `gravity` | Should the mob use gravity? | true |
| `remove-ai` | Should the mob's ai be removed on spawn? | false |
| `remove-mob` | Removes some of the mob's mechanic when it dies (set it to true if you don't know what you're doing) | true |
| `use-caster-name` | Should the mob use caster's name? | false |
| `add-look-at-player-ai` | Should the mob look at players? | false |
| `allow-spawn-in-midair` | Can the mob spawn in midair? | false |
| `nameplate-formatting` | Allow nameplate formatting? | false |
| `attack-spell` | Name of the spell which is casted when the mob attacks. | "" |
| `attributes` | Attribute list for the mob. | null |
| `potion-effects` | Potion effect list for the mob | null |

### Spell Example:

```yaml
Summon-Wolf:
    spell-class: ".targeted.SpawnMonsterSpell"
    name: "Summon Wolf"
    cooldown: 120
    entity-type: wolf
    location: caster
    tamed: true
```