# Block Data:

Block data is a pair of [Material](https://jd.papermc.io/paper/1.20/org/bukkit/Material.html) and its possible [block states](https://minecraft.fandom.com/wiki/Block_states). The material part is case insensitive, meaning it could be lowercase. Format:
```yml
material[state_1=value_1, state_2=value_2, ...]
```

## Examples:
```yml
# without state
block: "stone"
# with state
block: "quartz_stairs[waterlogged=true]"
```



---
# Projectile types:

One of:
- `arrow`
- `dragonfireball`
- `egg`
- `enderpearl`
- `fireball`
- `fishhook`
- `largefireball`
- `lingeringpotion`
- `llamaspit`
- `shulkerbullet`
- `smallfireball`
- `snowball`
- `spectralarrow`
- `splashpotion`
- `thrownexpbottle`
- `thrownpotion`
- `tippedarrow`
- `trident`
- `witherskull`
