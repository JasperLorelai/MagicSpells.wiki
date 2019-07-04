# Conjure Book Spell
**Description:** Spell conjures a book formated by the configuration.


[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/master/src/com/nisovin/magicspells/spells/instant/ConjureBookSpell.java)

## Configuration:
|       Option       |                                                                     Description                                                                    | Variable Type | Default Value |
|:------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------:|:-------------:|:-------------:|
| `add-to-inventory` | Defines if the book should be dropped or spawned in the next free slot.                                                                            |    Boolean    |      true     |
|   `pickup-delay`   | If `add-to-inventory` is set to false, this will determine the pickup delay in server ticks.                                                       |    Integer    |       0       |
|       `title`      | Supports color codes and the spell [parameters](https://github.com/TheComputerGeek2/MagicSpells/wiki/ConjureBookSpell#parameters)                  |     String    |      Book     |
|      `author`      | Supports color codes and the spell [parameters](https://github.com/TheComputerGeek2/MagicSpells/wiki/ConjureBookSpell#parameters)                  |     String    |     Steve     |
|       `pages`      | String list that supports color codes and the spell [parameters](https://github.com/TheComputerGeek2/MagicSpells/wiki/ConjureBookSpell#parameters) |  String List  |      null     |
|       `lore`       | Item lore. Supports color codes.                                                                                                                   |  String List  |      null     |
|      `gravity`     | Defines whether the dropped item should float.                                                                                                     |    Boolean    |      true     |

# Example:
```yml
book:
    spell-class: ".instant.ConjureBookSpell"
    add-to-inventory: false
    pickup-delay: 100
    title: "Book of Magic"
    author: "nisovin"
    pages: ["&9Looks like...","&9You were fooled &4{{disp}}&9."]
    effects:
      cloud:
        position: special
        effect: particlecloud
        particle-name: endRod
        radius: 2
        radius-per-tick: .01
        duration: 100
        y-offset: .2
```