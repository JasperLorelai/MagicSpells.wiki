> [!NOTE]
> **To Wiki Contributors:**
>
> Below a list of undocumented Beta 13 features. If you want to document something from it, please remove it from this page. Please leave a version notice for the documented item because as of writing we support Beta 11 through 13. After this list, we should revisit all options and mark if they support GVR expressions.

Here's a list of spell options added that configure GVR behaviour in spells.



* `SilenceSpell`:

| Option | Description | Type | Default | Supports Expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `power-affects-duration` | **Since Beta 13.** | Boolean | `true` | `true` |



* `SpellHasteSpell`:

| Option | Description | Type | Default | Supports Expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `power-affects-cast-time-mod-amt` | **Since Beta 13.** | Boolean | `true` | `true` |
| `power-affects-cooldown-mod-amt` | **Since Beta 13.** | Boolean | `true` | `true` |
| `constant-cast-time-mod-amt` | **Since Beta 13.** Defines expression evaluation behaviour. | Boolean | `true` | `true` |
| `constant-cooldown-mod-amt` | **Since Beta 13.** Defines expression evaluation behaviour. | Boolean | `true` | `true` |



* `StunSpell`:

| Option | Description | Type | Default | Supports Expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `power-affects-duration` | **Since Beta 13.** | Boolean | `true` | `true` |



* `ThrowBlockSpell`:

| Option | Description | Type | Default | Supports Expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `power-affects-damage` | **Since Beta 13.** | Boolean | `true` | `true` |



* `VelocitySpell`:

| Option | Description | Type | Default | Supports Expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `power-affects-speed` | **Since Beta 13.** | Boolean | `true` | `true` |



* `VolleySpell`:

| Option | Description | Type | Default | Supports Expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `resolve-options-per-arrow` | **Since Beta 13.** Defines expression evaluation behaviour. | Boolean | `false` | `true` |



* `WallSpell`:

| Option | Description | Type | Default | Supports Expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `power-affects-wall-width` | **Since Beta 13.** | Boolean | `true` | `true` |
| `power-affects-wall-height` | **Since Beta 13.** | Boolean | `true` | `true` |
| `power-affects-wall-duration` | **Since Beta 13.** | Boolean | `true` | `true` |



* `WindglideSpell`:

| Option | Description | Type | Default | Supports Expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `constant-height` | **Since Beta 13.** Defines expression evaluation behaviour. | Boolean | `true` | `true` |
| `constant-velocity` | **Since Beta 13.** Defines expression evaluation behaviour. | Boolean | `true` | `true` |



* `WindwalkSpell`:

| Option | Description | Type | Default | Supports Expressions |
|:-------|:------------|:----:|:-------:|:--------------------:|
| `constant-max-y` | **Since Beta 13.** Defines expression evaluation behaviour. | Boolean | `true` | `true` |
| `constant-fly-speed` | **Since Beta 13.** Defines expression evaluation behaviour. | Boolean | `true` | `true` |
| `constant-max-altitude` | **Since Beta 13.** Defines expression evaluation behaviour. | Boolean | `true` | `true` |
