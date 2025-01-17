# Value Types:

| Value | Type | Extra | Default |
|:-----:|:----:|:------|:-------:|
| `attribute` | [Attribute](Registry#attributes) |  |  |
| `value` | Integer |  |  |
| `operation` | [Operation](https://jasperlorelai.eu/paperdocs/org/bukkit/attribute/AttributeModifier.Operation.html#enum-constant-summary) | Aliases:<br>- `add_number`: `add` & `add_value`<br>- `add_scalar`: `multiply_base` & `add_multiplied_base`<br>- `multiply_scalar_1`: `multiply_scalar`, `multiplyscalar`, `multiply`, `multiply_total`, `add_multiplied_total` | `add_number` |
| `slot` | **Before 4.0 Beta 16:**<br>[Equipment Slot](https://jasperlorelai.eu/paperdocs/org/bukkit/inventory/EquipmentSlot.html#enum-constant-summary)<br>Leave undefined for all slots<br><br>**Extended since 4.0 Beta 16:**<br>[Equipment Slot Group](https://jasperlorelai.eu/paperdocs/org/bukkit/inventory/EquipmentSlotGroup.html#field-summary)<br>`*` can be an alias for `any` |  | `any` |
| `operation` | [Operation](https://jasperlorelai.eu/paperdocs/-/org/bukkit/attribute/AttributeModifier.Operation.html) | Aliases:<br>- `add_number`: `add` & `add_value`<br>- `add_scalar`: `multiply_base` & `add_multiplied_base`<br>- `multiply_scalar_1`: `multiply_scalar`, `multiplyscalar`, `multiply`, `multiply_total`, `add_multiplied_total` | `add_number` |
| `slot` | **Before 4.0 Beta 16:**<br>[Equipment Slot](https://jasperlorelai.eu/paperdocs/-/org/bukkit/inventory/EquipmentSlot.html)<br>Leave undefined for all slots<br><br>**Extended since 4.0 Beta 16:**<br>[Equipment Slot Group](https://jasperlorelai.eu/paperdocs/-/org/bukkit/inventory/EquipmentSlotGroup.html)<br>`*` can be an alias for `any` |  | `any` |
| `id` | [Resource location](https://minecraft.wiki/w/Resource_location) with the default `magicspells` namespace |  | Unique UUID |



# String Form:

> [!NOTE]
> ## Before `4.0 Beta 16`:

The `slot` option only works when the attributes are defined on [[Magic Items]].
```
<attribute> <value> <operation> [slot]
```


> [!NOTE]
> ## Since `4.0 Beta 16`:

```
<attribute> <value> <operation> <slot> <id>
```


## Example:

```yml
attributes:
  - generic_movement_speed 1 add_number
```



# Config Form:

> [!NOTE]
> **Since 4.0 Beta 16**

List of config sections, compact or not.

```yml
attributes:
  # Flow style section
  - {attribute: "", value: "", operation: , slot: ""}
  # Block style section
  - attribute:
    value:
    operation:
    slot:
```
