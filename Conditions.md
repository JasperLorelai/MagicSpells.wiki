# Conditions
Some conditions don't require a condition variable. If they do it will be specified throughout this documentation as  "**ConditionVar**".

### Conditions:
- `absorption` - **ConditionVar** format: [`[operator]`](#operator)`[number]`
- `age` - **ConditionVar** accepts `baby` or `adult`
- `alive` - Player's time since last death, specified in ticks. **ConditionVar** format: [`[operator]`](#operator)`[number]`
- `beneficial` - Passes if the spell was marked as a benefitial spell.
- `behindtarget` - If the spell can target an entity, it checks if the entity is standing behind its target.
- `biome` - Passes if the entity is in the biome. The value can be one biome or multiple seperated by a comma, but no space.
- `blocking` - Passes if the player is blocking with a shield.
- `buffactive` - **ConditionVar** accepts the internal name of a buff spell.
- `canpickupitems` - If the target can pick up items.
- `chance` - This generates a random number below 100. If the **ConditionVar** is lower than this number, the condition passes. This condition is in that way random.
- `collection` - More information about collections can be found [on this guide](http://magicspells.site.nfoservers.com/forums/discussion/6/tutorial-modifiers-ii-modifier-collections#latest)
- `customname` - Passes if the entity's custom name is equal to the **ConditionVar**. This does not work with players. Spaces must be replaced by "__" or you can check it maches the value of an ms string variable value with `%var:stringVar%`.
- `customnamevisible`
- `day` - Passes if time is greater than `0` and less than `13000`.
- `disguised` - Passes iff the player is presently disguised using a [Disguise spell](https://github.com/TheComputerGeek2/MagicSpells/wiki/DisguiseSpell) which has the internal spell name defined with **ConditionVar**.
- `displayname` - Passes if the target's display name is equal to **ConditionVar** - case insensitive and it supports color codes.
- `distance` - Calculates the block distance between the entity and the targeted entity/location. **ConditionVar** format: [`[operator]`](#operator)`[number]`
- `durability` - Valid slots: `helm`, `helmet`, `chestplate`, `leggings`, `boots`, `offhand`, `hand`, `mainhand`. **ConditionVar** format: `[slot]`[`[operator]`](#operator)`[number],[slot]`[`[operator]`](#operator)`[number]...`
- `elevation` - **ConditionVar** format: [`[operator]`](#operator)`[number]`
- `entitytype` - If entity's type matches **ConditionVar** (or if it's a list then at least one element in the list). Valid element (types): `player`, `monster`, `animal`, or an entity type.
- `facing` - If the entity is facing one of the valid directions specified by the **ConditionVar**. Valid directions: `south`, `west`, `north`, `east`.
- `falling` - If the entity is falling.
- `flying` - If the player is flying.
- `food` - **ConditionVar** format: [`[operator]`](#operator)`[number]`
- `gliding` - If the entity is gliding (elytra flight can be enabled without them being equipped).
- `griefpreventionisowner` - If the claim the player is in recognises them as its owner.
- `hasitem` - **ConditionVar** can be an [Item Format](#item-format) or multiple, seperated by a comma, no space after.
- `hasitemamount` - Checks the entity's item quantity of a [Predefined Item](https://github.com/TheComputerGeek2/MagicSpells/wiki/predefined-items) specified in **ConditionVar** with the format: [`[operator]`](#operator)`[number];[predefinedItemName]`.
- `hasitemprecise` - If the entity has the [Predefined Item](https://github.com/TheComputerGeek2/MagicSpells/wiki/predefined-items)  specified in **ConditionVar** in their inventory.
- `hasmark` - If the player has a mark set specified in **ConditionVar** as the mark's internal spell name.
- `hastarget` - Passes if the entity has a target.
- `health` - Checks the entity's health with **ConditionVar**'s format: [`[operator]`](#operator)`[number](%)`.
- `holding` - Passes if the entity is holding the item specified in **ConditionVar** using the [Item Format](#item-format). This could be one item or multiple. seperated by a comma, no space after.
- `holdingprecise` - Passes if the entity is holding the [Predefined Item](https://github.com/TheComputerGeek2/MagicSpells/wiki/predefined-items)  specified in **ConditionVar**.
- `inblock` - If the entity is inside the block or blocks specified in **ConditionVar**.
- `incuboid` - Passes if the entity is inside the cuboid location specified in **ConditionVar**. A cuboid region is the region between two opposite corner locations defined by this format: `world,x1,y1,z1,x2,y2,z2`
- `innomagiczone` - Passes if the entity is inside the [No Magic Zone](https://github.com/TheComputerGeek2/MagicSpells/wiki/Configuration#no-magic-zones) specified in **ConditionVar**.
- `inregion` - Passes if the entity is inside the WorldGuard region specified in **ConditionVar** with the format: `world:regionName`
- `isnpc` - Passes if the target is an NPC.
- `lastdamagetype` . Passes if the entity's last [Damage Type](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/event/entity/EntityDamageEvent.DamageCause.html) matches the one specified in **ConditionVar**.
- `lastlife` - Checks the alive time of the previus life, which is specified in ticks using the **ConditionVar** format:  [`[operator]`](#operator)`[number]`
- `leaping` - Passes if the entity is in air because their velocity was changed by the leap spell specified in **ConditionVar** (the internal name).
- `level` - Checks the user's level using the **ConditionVar** format:  [`[operator]`](#operator)`[number]`
- `lightlevel` - Checks the entity's light level using the **ConditionVar** format:  [`[operator]`](#operator)`[number]`
- `lookingatblock` - If the entity is looking at the block type specified in **ConditionVar**. This can be one block or multiple seperated by a comma, with no space after.
- `mana` - Checks the player's mana using the **ConditionVar** format:  [`[operator]`](#operator)`[number](%)`
- `maxmana` - Checks the player's max mana using the **ConditionVar** format:  [`[operator]`](#operator)`[number](%)`
- `money` - Checks the player's money using the **ConditionVar** format:  [`[operator]`](#operator)`[number]`
- `moonphase` - Passes if the entity's location present moon phase matches the one specified in **ConditionVar**. Valid phases: `full`, `new`, `waning`, `waxing`, `waning_gibbous`, `last_quarter`, `waning_crescent`, `waxing_crescent`, `first_quarter`, `waxing_gibbous`.
- `name` - Passes if the player's username or display name is equal to the **ConditionVar**. This does work with other entities and it does not support the space character - use CustomName condition instead.
- `namepattern` - Passes if the entity's name, or the player's username or display name matches the regex pattern specified in the **ConditionVar**.
- `night` - Passes if time is greater than `13000 ` and less than `23000`.
- `offhand` - Passes if the player is holding, in the offhand slot, the item specified in **ConditionVar** using the [Item Format](#item-format). This can be one item or multiple seperated by a comma, no space after.
- `onblock` - Passes if the entity is standing on the block or blocks specified in **ConditionVar**. This can be one item or multiple seperated by a comma, no space after.
- `oncooldown` - Passes if the player has the spell specified in **ConditionVar** is currently on cooldown.
- `onfire` - Passes if the entity is presently on fire.
- `onground` - Passes if the entity is on ground.
- `onleash` - Passes if the entity is leashed.
- `onsameteam` - Passes if the player is in the same scoreboard team as the targeted player.
- `onteam` - Passes if the player is in the scoreboard  team that matches **ConditionVar**.
- `openslots` - Check the player's empty inventory slots using the **ConditionVar** format:  [`[operator]`](#operator)`[number]`
- `outside` - Passes if the entity or location has no blocks above it.
- `overblock` - Passes if the entity or location has blocks specified in **ConditionVar** using the format: `blockType;height`. `blockType` can be multiple block types seperated by a comma, no space after.
- `oxygen` - Check's the entity's oxygen level using the **ConditionVar** format:  [`[operator]`](#operator)`[number]`
- `permission` - Passes if the player has the permission specified in **ConditionVar**. This passes anyway if they have the wildcard permission.
- `pitch` - Checks the entity's pitch using the **ConditionVar** format:  [`[operator]`](#operator)`[number]`
- `playercount` - Checks the server's player count using the **ConditionVar** format:  [`[operator]`](#operator)`[number]`
- `playeronline` - Passes if an online player's username matches the **ConditionVar**.
- `pluginenabled` -	Passes if a presently enabled plugin's name matches **ConditionVar**.
- `potioneffect` - Passes if the entity has an active potion effect that matches the **ConditionVar**'s format: `effectType` or `effectType:potency`
- `power` - Checks the spell's power using the **ConditionVar** format:  [`[operator]`](#operator)`[number]`
- `rainingcondition` - Passes if it's raining at entity's location or targeted location.
- `receivingredstone` -	Checks the targeted location's redstone signal of power using the **ConditionVar** format:  [`[operator]`](#operator)`[number]`
- `richerthan`	- Passes if the player is richer than the targeted player.
- `riding` - Passes if the entity is riding the entity type specified in **ConditionVar**.
- `roof` - Passes if the entity has a block, that isn't air, above them. You can specify a hight to check for in **ConditionVar**, default is 10.
- `rotation` - Check's player's yaw (but supports negative degrees) using the **ConditionVar** format:  [`[operator]`](#operator)`[number]`
- `saturation` - Checks the player's saturation level using the **ConditionVar** format:  [`[operator]`](#operator)`[number]`
- `sneaking` - Passes if the player is sneaking.
- `spellcaststate` - Passes if this spell's cast state matches **ConditionVar**.
- `spelltag` - Passes if this spell's tag matches **ConditionVar**.
- `sprinting` - Passes if the player is sprinting.
- `storm` - Passes if there's a storm at the entity's location or at the targeted location.
- `swimming` - Passes if the player is swimming.
- `targetmaxhealth` - Checks the targeted entity's max health using the **ConditionVar** format:  [`[operator]`](#operator)`[number]`
- `targeting` - Passes if the spell is targeting an entity type that matches at least one element of **ConditionVar**. Valid list: `caster` or an entity type. One type or multiple seperated by a comma, no space after. If nothing is specified it will assume that all types are allowed.
- `testforblock` - Passes if the location specified has a block, all specified using **ConditionVar**'s format: `world,x,y,z=blockType`
- `thundering` - Passes if the weather is currently "thunder" at the entity's location or the targeted location.
- `time` - Passes if time at the entity's location or the targeted location is within range specified with **ConditionVar**'s format: `startTime-endTime`
- `underblock` - Passes if the entity or location is under a block. **ConditionVar** format: `blockType;height`. `blockType` can be multiple block types seperated by a comma, no space after.
- `uptime` - Passes if the time in seconds since the server started is greater than the amount specified in **ConditionVar**.
- `variablecompare` - Compares two caster's variables based on the selected operation. **ConditionVar** format: `firstVar(operation)secondVar`. The variables cannot be string variables. The valid relation operations are: `<`, `>` and `:` (the latter meaning equal).
- `variable` - Checks the player's variable using the **ConditionVar** format:  [`[operator]`](#operator)`[number]`
- `variablematches` - Passes if the player's value of the variable matches the value of the target's variable. The **ConditionVar** must be the variable name.
- `variablestringequals`	- Passes if the player's string variable value matches the one specified. **ConditionVar** format: `varName:value` . Value must be a string, with no space character.
- `wearing` - Passes if the player has any of the [Item Types](#item-type) specified in **ConditionVar** in the wearable slots.  Can be multiple item types seperated by a comma, no space after.
- `wearinginslot` - Passes if the player has the item specified in the specific wearable slot. **ConditionVar** format: `slot=itemType`
- `wearingprecise`	- Passes if the player is wearing the [Predefined Item](https://github.com/TheComputerGeek2/MagicSpells/wiki/predefined-items) specified in **ConditionVar** in any of their wearable slots.
- `world` - Passes if the entity or targeted location is in the world specified in **ConditionVar**.
- `worldguardbooleanflag` - **Broken, for the moment.**
- `worldguardmembership` - **Broken, for the moment.**
- `worldguardstateflag` - **Broken, for the moment.**
- `yaw` - Checks the entity's yaw value using the **ConditionVar** format:  [`[operator]`](#operator)`[number]`



### Operator:
When `[operator]` is mentioned in the **ConditionVar**, the following operators have to be specified:
- For equation: `=` or `:`
- For less than: `<`
- For greater than: `>`


### Item Format:
Item format: `materialName|customName`. The custom item name must have space characters replaced with "__".