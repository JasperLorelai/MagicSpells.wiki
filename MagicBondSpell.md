# MagicBondSpell Spell

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/4.0/core/src/main/java/com/nisovin/magicspells/spells/targeted/MagicBondSpell.java)

#### Targeted spell, creates a bond between the caster and targeted player which makes the target cast the same spells the caster does.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |
| duration | Duration of the spell (in ticks). | 200 |
| str-duration | Message sent to the caster and targeted player when the bond is over. | "" |
| spells | Spell list for the targeted player to cast. | none |
| denied-spells | Denied spell list for the targeted player to cast. | none |
| spell-tags | Spell tag list for the targeted player to cast. | none  |
| denied-spell-tags | Denied spell tag list for the targeted player to cast. | none |

Example:
````yaml
Magic-Bond:
    spell-class: ".targeted.MagicBondSpell"
    duration: 200
    effects:
        eff1:
            position: line
            distance-between: 0.25
            height-offset: 0.5
            effect: particles
            particle-name: end_rod
            horiz-spread: 0.1
            vert-spread: 0.1
            speed: 0.04
            count: 2
````

