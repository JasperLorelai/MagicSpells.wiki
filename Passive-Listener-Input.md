[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/InputListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `input`

> [!WARNING]
> **Since 4.0 Beta 17.** 


# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `false` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates on player movement input.



## [String Format](PassiveSpell#string-format-trigger) Options:

(Unsupported.)



## [Section Format](PassiveSpell#section-format-trigger) Options:

| Option | Description | Type |
|:-------|:------------|:----:|
| `on-press` | Checks if the keys were pressed. | [Input Type](Other-Data-Types#input-type) List |
| `on-release` | Checks if the keys were released. | [Input Type](Other-Data-Types#input-type) List |
| `old-input` | Checks if the old input had the specified keys held. | [Predicate](Other-Data-Types#predicate) of [Input Type](Other-Data-Types#input-type) |
| `new-input` | Checks if the new input has the specified keys held. | [Predicate](Other-Data-Types#predicate) of [Input Type](Other-Data-Types#input-type) |

```yml
triggers:
  - trigger: input
    on-press: ["jump", "left"]
    on-release: ["sneak", "right"]
    old-input: "left | right"
    new-input: "!left & !right"
```
