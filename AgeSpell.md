# Age Spell
##### Targeted spell. A spell that sets the age of animals.

**Configuration Options**:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| age | The age negative values will give you a baby. | 0 |
| set-maturity  | If set to false won't change the state of the animal. | true |
| apply-age-lock | If set to true locks the animal at the set age. | false |

**Example:**
````yaml
age:
    spell-class: ".targeted.AgeSpell"
    age: 0
    set-maturity: true
    apply-age-lock: false
````
