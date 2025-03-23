# Value Types:

| Value | Type | Default |
|:-----:|:----:|:-------:|
| `type` | [Potion effect](Registry#potion-effect-type) |  |
| `duration` | Integer (ticks) | `0` |
| `strength` | Integer | `0` |
| `ambient` | Boolean | `false` |
| `hidden` | Boolean | `true` |
| `icon` | Boolean | `true` |



# String Form:

This form does not support **4.0 Beta 13's** dynamic values (expressions).
```yml
potion-effects:
  #- <effect> <duration> <strength> <hidden> <ambient> <icon>
  - speed 100 4 false false true
```



# Config Form:

List of config sections, compact or not. **Since 4.0 Beta 13** these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions.

```yml
potion-effects:
  # Flow style section
  - {type: speed, duration: 100, strength: 4, ambient: false, hidden: false, icon: true}
  # Block style section
  - type: speed
    duration: 100
    strength: 4
    ambient: false
    hidden: false
    icon: true
```
