> [!NOTE]
> **To Wiki Contributors:**
>
> Below a list of undocumented Beta 13 features. If you want to document something from it, please remove it from this page. Please leave a version notice for the documented item because as of writing we support Beta 11 through 13. After this list, we should revisit all options and mark if they support GVR expressions.

Here's a list of spell options added that configure GVR behaviour in spells.

| Class | Option and its default |
|-------|------------------------|
| SilenceSpell | `power-affects-duration: true` |
| SpellHasteSpell | `power-affects-cast-time-mod-amt: true`<br>`power-affects-cooldown-mod-amt: true`<br>`constant-cast-time-mod-amt: true`<br>`constant-cooldown-mod-amt: true` |
| StunSpell | `power-affects-duration: true` |
| ThrowBlockSpell | `power-affects-damage: true` |
| VelocitySpell | `power-affects-speed: true` |
| VolleySpell | `resolve-options-per-arrow: false` |
| WallSpell | `power-affects-wall-width: true`<br>`power-affects-wall-height: true`<br>`power-affects-wall-duration: true` |
| WindglideSpell | `constant-height: true`<br>`constant-velocity: true` |
| WindwalkSpell | `constant-max-y: true`<br>`constant-fly-speed: true`<br>`constant-max-altitude: true` |
