> [!NOTE]
> **To Wiki Contributors:**
>
> Below a list of undocumented Beta 13 features. If you want to document something from it, please remove it from this page. Please leave a version notice for the documented item because as of writing we support Beta 11 through 13. After this list, we should revisit all options and mark if they support GVR expressions.

Here's a list of spell options added that configure GVR behaviour in spells.

| Class | Option and its default |
|-------|------------------------|
| `ItemSpray` spell effect | `resolve-force-per-item: false` |
| ClaritySpell | `constant-multiplier: true` |
| CombustSpell | `constant-fire-tick-damage: true` |
| ConfusionSpell | `power-affects-radius: true` |
| DamageEmpowerSpell | `constant-damage-multiplier: true` |
| DestroySpell | `resolve-damage-per-block: false`<br>`resolve-velocity-per-block: false`<br>`resolve-max-height-per-block: false`<br>`resolve-velocity-type-per-block: false` |
| DodgeSpell | `constant-distance: true` |
| DotSpell | `power-affects-damage: true` |
| DowseSpell | `power-affects-radius: true` |
| DrainlifeSpell | `power-affects-amount: true` |
| EmpowerSpell | `constant-multiplier: true` |
| EntombSpell | `power-affects-duration: true` |
| ExplodeSpell | `power-affects-explosion-size: true`<br>`power-affects-damage-multiplier: true` |
| FarmSpell | `power-affects-radius: true`<br>`resolve-growth-per-crop: false`<br>`resolve-crop-type-per-crop: false` |
| FireballSpell | `power-affects-damage-multiplier: true`<br>`power-affects-no-explosion-damage: true` |
| FlamewalkSpell | `constant-radius: true`<br>`constant-fire-ticks: true` |
| ForcebombSpell | `power-affects-force: true` |
| ForcepushSpell | `power-affects-force: true` |
| GeyserSpell | `power-affects-damage: true`<br>`power-affects-velocity: true` |
| GlowSpell | `power-affects-duration: true` |
| HealSpell | `power-affects-heal-amount: true` |
| HomingProjectileSpell | `power-affects-velocity: true` |
| LeapSpell | `power-affects-velocity: true` |
| LightningSpell | `power-affects-additional-damage: true` |
| MagnetSpell | `power-affects-radius: true`<br>`power-affects-velocity: true`<br>`resolve-velocity-per-item: false` |
| ManaRegenSpell | `constant-regen-mod-amt: true` |
| ManaSpell | `power-affects-mana: true` |
| ModifyCooldownSpell | `power-affects-seconds: true`<br>`power-affects-multiplier: true` |
| PainSpell | `power-affects-damage: true` |
| PhaseSpell | `power-affects-max-distance: true` |
| PurgeSpell | `power-affects-radius: true` |
| ReflectSpell | `constant-reflected-spell-power-multiplier: true` |
| RemoveMarksSpell | `power-affects-radius: true` |
| RepairSpell | `resolve-repair-amount-per-item: false` |
| ReplaceSpell | `resolve-duration-per-block: false` |
| ResistSpell | `constant-multiplier: true` |
| SeeHealthSpell | `constant-symbol: true`<br>`constant-bar-size: true` |
| SilenceSpell | `power-affects-duration: true` |
| SpellHasteSpell | `power-affects-cast-time-mod-amt: true`<br>`power-affects-cooldown-mod-amt: true`<br>`constant-cast-time-mod-amt: true`<br>`constant-cooldown-mod-amt: true` |
| StunSpell | `power-affects-duration: true` |
| ThrowBlockSpell | `power-affects-damage: true` |
| VelocitySpell | `power-affects-speed: true` |
| VolleySpell | `resolve-options-per-arrow: false` |
| WallSpell | `power-affects-wall-width: true`<br>`power-affects-wall-height: true`<br>`power-affects-wall-duration: true` |
| WindglideSpell | `constant-height: true`<br>`constant-velocity: true` |
| WindwalkSpell | `constant-max-y: true`<br>`constant-fly-speed: true`<br>`constant-max-altitude: true` |
