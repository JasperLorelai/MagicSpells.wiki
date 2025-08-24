[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/passive/InventoryClickListener.java)

[`PassiveSpell`](PassiveSpell) trigger: `inventoryclick`



# Properties:

| Property | Value |
|:--------:|:-----:|
| Cancellable | `true` |
| Has Entity Target | `false` |
| Has Location Target | `false` |



# Description:

The listener activates whenever a player performs an inventory action.



## [String Format](PassiveSpell#string-format-trigger) Options:

Each argument is optional:
- `action` - May be `null` (all actions) or an [InventoryAction](https://jasperlorelai.eu/paperdocs/-/org/bukkit/event/inventory/InventoryAction.html).
- `clickedItem` - Item in the clicked inventory slot (if any). It may be `null` or an item using the [[Magic Item String]] format.
- `cursorItem` - Item on the player's cursor (if any). It may be `null` or an item using the [[Magic Item String]] format.
```yml
triggers:
    - inventoryclick (action) (clickedItem) (cursorItem)
```



## [Section Format](PassiveSpell#section-format-trigger) Options:

> [!NOTE]
> Since **4.0 Beta 18**

| Option | Description | Type | Supports [expressions](Expression#string) |
|:-------|:------------|:----:|:-:|
| `click` |  | [ClickType](https://jasperlorelai.eu/paperdocs/-/org/bukkit/event/inventory/ClickType.html) | `true` |
| `action` |  | [InventoryAction](https://jasperlorelai.eu/paperdocs/-/org/bukkit/event/inventory/InventoryAction.html) | `true` |
| `slot-type` |  | [SlotType](https://jasperlorelai.eu/paperdocs/-/org/bukkit/event/inventory/InventoryType.SlotType.html) | `true` |
| `hotbar-item` | Available with `click: number_key` | [[Magic Item String]] | `false` |
| `current-item` |  | [[Magic Item String]] | `false` |
| `cursor-item` |  | [[Magic Item String]] | `false` |
