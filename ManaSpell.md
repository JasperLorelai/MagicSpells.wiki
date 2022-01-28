# Mana Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/instant/ManaSpell.java)

##### Instant spell. A spell that restores mana.


**Configuration Options**:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| mana  | How much mana to restore. Negative value takes mana instead.  |  25  |

**Example:**
````yaml
mana:
  spell-class: ".instant.ManaSpell"
  name: mana
  cooldown: 30
  cast-item: stick
  cost:
    - health 2
  str-cost: "2 health"
  mana: 25
````
