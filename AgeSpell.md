# Age Spell
##### Targeted spell. A spell that sets the age of animals.


**Configuration Options**:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| apply-age-lock  | If set to true locks the animal at the set age.   |  false   |
| set-maturity  | If set to false won't change the state of the animal.   |  true   |
| age  | The age negative values will give you a baby.   |  0   |

**Example:**
````yaml
age:
  spell-class: ".targeted.AgeSpell"
  apply-age-lock: false
  set-maturity: true
  age: 0

````
