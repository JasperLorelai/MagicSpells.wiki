# Blink Spell
##### Targeted spell. Warps to targeted block


**Configuration Options**:

| Option  | Description | Default Value |
| ------------- | ------------- | ------------- |
| pass-through-ceiling  | Whether to pass through ceilings or not.  |  false  |
| smoke-trail  | Whether to leave a smoke trail behind or not.  |  true  |
| str-cant-blink  | If the blink fails it wll send this message.  |  You can't blink there.  |
###### PS. Range option controls how far the caster can blink

**Example:**
````yaml
blink:
  spell-class: ".targeted.BlinkSpell"
  range: 20

````
