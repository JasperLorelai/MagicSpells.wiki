
Modifiers allow an action to take place when a condition is met upon a spell being casted. For example, spells can be require a condition to pass in order to cast successfully.

[Source Code](https://github.com/TheComputerGeek2/MagicSpells/tree/master/src/com/nisovin/magicspells/castmodifiers)

## Configuration:
There are two types of modifier configurations:
* Single - Action done based on one condition.
* Modifier collections - Action done based on multiple conditions. A pass condition can be specified where you can decide if the collection passes when ALL conditions pass or if ANY of the listed conditions passing is enough for the whole collection to pass. XOR defines that the collection can pass only if one of the listed conditions passes.

You can take a closer look in modifier collections [**on this guide**](http://magicspells.site.nfoservers.com/forums/discussion/6/tutorial-modifiers-ii-modifier-collections#latest), but on this page we will only cover modifiers that are paired with a condition and and an action for the condition.

Modifiers are a general spell option that contains a list of strings. Each of these strings contain a modifier, a pair with one condition and one action. The format for a modifier can be seen below. What's specified in round brackets is always required, what's specified in square brackets is only required if the condition or action expects a `var` value - more about these variables will be covered on the Modifier Conditions and Modifier Actions pages.
### ([condition](https://github.com/TheComputerGeek2/MagicSpells/wiki/Conditions)) [condition var] ([action](https://github.com/TheComputerGeek2/MagicSpells/wiki/Actions)) [action var]`

You can specify a string to be sent to the caster of the spell if all modifiers fail to cast using the option `str-modifier-failed`. You can also send a string if a specific modifier fails by seperating the message from the modifier with `$$`. Here's an example:
```yml
modifiers:
    - onground require$$You must be on ground to cast this spell!
    # Color code supported
    - day required$$&4It must be &6day &4for this spell to cast successfully.
```

If you prepend the character `!` (and surround the modifier string in quotes because yaml will screech at you), the condition outcome would be inverted. Say your modifier is `day require`. An inverted version, a condition that would only pass if it's night time, could be `day deny` and `night require`, but it can also be `"!day require"`.

You might ask what the point of this is. There is a modifier action `castinstead (spell)` that will cast a different specified spell if the condition passes. So you could have something like `day castinstead setNight`.

Some conditions do not have a dualistic sibling (e.g. night and day), an inverted version of the condition. Say you configured the modifier `facing` to cast instead a spell if you're facing west, you would do `facing west castinstead (spell)`. Now, if you want this other spell to only be casted instead if the caster is not facing west but some other direction, you can use `"!facing west castinstead (spell)"`.

## Read further:
- [Modifier Conditions](https://github.com/TheComputerGeek2/MagicSpells/wiki/Conditions)
- [Modifier Actions](https://github.com/TheComputerGeek2/MagicSpells/wiki/Actions)