Targeted spell.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| parse-to | The value you are changing the variable to. | "" |
| expected-value | The value that you want to change. | "" |
| parse-to-variable | The name of the variable you want to parse. | "" |  
| variable-to-parse | The name of the variable that you want parsed. | "" |

Example:
````yaml
Parse:
    spell-class: ".targeted.ParseSpell"
    target-self: true
    variable-to-parse: Greeting
    expected-value:  Hello
    parse-to-variable: Greeting
    parse-to: Goodbye
````