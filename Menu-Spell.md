##### A spell that opens a GUI with options


**Configuration Options**:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| title  | The title of the GUI  |  Window Title  + <spellName>   |
| delay  | Delays the GUI in **TICKS** before it opens  |  0  |
| require-entity-target  | If set to true targets entities to cast the spell on  |  false  |
| require-location-target  | If set to true targets locations to cast the spell at  |  false  |
| target-opens-menu-instead  | If set to true opens the GUI for the targeted entity **IF** require-entity-target is true  |  false  |
| bypass-normal-cast  | If set to false it will check for Reagents/Modifiers/Messages/Cooldowns  |  true  |
| option  | A configuration section has it's own options  |    |
| stay-open-non-option  | If set to true, when empty slots are clicked, menu will stay open  | false   |


**Example:**
````yaml
Menu:
    spell-class: ".MenuSpell"
    name: "Menu"
    cooldown: 2
    bypass-normal-cast: false # Since this is false it will check the Cooldowns, Regeants, Modifiers, Etc for the casted spell
    delay: 20 # Will wait 20 ticks(1 second) before opening the menu up
    options: # You can have more than one defined option
        option1: # The name of the option can be anything
            slot: 0 # The first slot starts from 0 not 1(don't go higher than slot #53 you will break the menu)
            item: stone # The item to display id of items can be used below 1.13 can be a configuration section
            power: 1 # cast power of the spell
            quantity: 64 # the number of the item to display
            modifiers: [] # A list of Modifiers
            stay-open: false # When false closes the menu if you select this option
            spell: StoneDummy # Spell to cast
        option2:
            slot: 1
            item: stone
            power: 1
            quantity: 32
            modifiers: []
            stay-open: true # When true leaves the menu open if you select this option
            spell: StoneDummy
StoneDummy: # This does nothing just for the sake of the showcase
    spell-class: ".instant.DummySpell"
    str-cast-self: "This spell does Nothing!"
````

**Another Example(Requires a bit of knowledge on variables):**
````yaml
CoordsMenu: # A simple example yet great way to use variable replacement in a MenuSpell
    spell-class: ".MenuSpell"
    name: "Coordinates Menu"
    cast-item: compass
    title: "&4This GUI shows your coordinates!"
    cooldown: 1
    delay: 0
    options:
        coordinates:
            slot: 1
            item: # In this case the item option is a configuration section
              type: compass
              name: "&7&lCoordinates"
              lore:
                - "&9You are now at..."
                - "&cX: &4%var:meta_location_x:0% &cY: &4%var:meta_location_y:0% &cZ: &4%var:meta_location_z:0%"
            stay-open: true
            spell: dummy
        bedcordinates:
            slot: 7
            item:
              type: bed
              name: "&b&lBed Coordinates"
              lore:
                - "&9You are now at..."
                - "&cX: &4%var:meta_bed_location_x:0% &cY: &4%var:meta_bed_location_y:0% &cZ: &4%var:meta_bed_location_z:0%"
            stay-open: true
            spell: dummy
dummy:
    spell-class: ".instant.DummySpell"
````
