[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/instant/DialogSpell.java)

```yml
spell-class: ".instant.DialogSpell"
```

> [!IMPORTANT]
> **Since 4.0 Beta 19.**



# [`targeting` cast argument values](Cast-arguments#targeting):

| Value | Supported |
|:------|:---------:|
| `entity` | `true` |
| `location` | `false` |
| `entity_from_location` | `false` |



# Description:

Instant spell, which opens a [vanilla dialog](https://minecraft.wiki/w/Dialog). Most of these options support dynamic values through [numeric](Expression#function) or [string](Expression#string) expressions. Some exceptions will log at config-time, but expressions will only log exceptions for invalid values at cast-time if the plugin's debug is enabled using `/ms debug`.

![Dialog Example](https://files.jasperlorelai.eu/magicspells/images/dialog_all_inputs.png "Dialog example")


## Server Links:

If you want to add URLs to the Server Links button in the pause menu (a button which only appears if there are Server Links on the server), you'll have to use a plugin which supports this feature, like [AdvancedLinks](https://modrinth.com/plugin/advancedlinks).

![Dialog Server Links](https://files.jasperlorelai.eu/magicspells/images/dialog_server_links.png "Dialog Server Links")



# Configuration:

| Option | Description | Type | Required | Supports expressions |
|:-------|:------------|:----:|:--------:|:--------------------:|
| `copy-from` |  | [Namespaced ID](https://minecraft.wiki/w/Identifier) | `false` | `true` |
| `base` |  | [Base Config](#base-config) | `true` |  |
| `dialog-type` |  | [Dialog Type](#dialog-type) | `true` |  |



---
## Base Config:

| Option | Description | Type | Default | Required | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------:|:--------------------:|
| `title` |  | [Rich Text](Expression#rich-text) |  | `true` | `true` |
| `can-close-with-escape` |  | Boolean | `true` | `false` | `true` |
| `after-action` | `wait_for_response` waits for 5s before fully closing the dialog. It is useful when your dialog leads to another dialog, to ensure the game doesn't allow head movement between dialogs, breaking immersion. | [DialogAfterAction](https://jasperlorelai.eu/paperdocs/-/io/papermc/paper/registry/data/dialog/DialogBase.DialogAfterAction.html) | `close` | `false` | `true` |
| `body` |  | List of [Body Elements](#body-element) | `false` |  |
| `inputs` |  | List of [Body Inputs](#body-input) | `false` |  |


### Body Element:

| Option | Type | Required | Supports expressions |
|:-------|:----:|:--------:|:--------------------:|
| `type` | [`item`](#body-item) or [`message`](#plain-message) | `true` | `false` |

```yml
# Example:
body:
  - type: item
    item: magic_item
    description:
      message: Message
      width: 200
    show-decorations: true
    width: 16
    height: 16

  - type: message
    message: Message
    width: 200
```


#### Body Item:

| Option | Description | Type | Default | Required | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------:|:--------------------:|
| `item` |  | [[Magic Item String]] |  | `true` | `false` |
| `description` |  | [Plain Message](#plain-message) |  | `false` |  |
| `show-decorations` | Defines whether the item count and damage count are rendered. | Boolean | `true` | `false` | `true` |
| `show-tooltip` |  | Boolean | `true` | `false` | `true` |
| `width` | Within `[1, 256]` | Integer | `16` | `false` | `true` |
| `height` | Within `[1, 256]` | Integer | `16` | `false` | `true` |


#### Plain Message:

| Option | Description | Type | Default | Required | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------:|:--------------------:|
| `message` |  | [Rich Text](Expression#rich-text) |  | `true` | `true` |
| `width` | Within `[1, 1024]` | Integer | `200` | `false` | `true` |


### Body Input:

| Option | Type | Required | Supports expressions |
|:-------|:----:|:--------:|:--------------------:|
| `type` | [`bool`](#input-bool), [`number_range`](#input-number_range), [`single_option`](#input-single_option), or [`text`](#input-text) | `true` | `false` |


#### Input `bool`:

| Option | Description | Type | Default | Required | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------:|:--------------------:|
| `key` | Can be `_`, letters, or digits. | String |  | `true` | `true` |
| `label` |  | [Rich Text](Expression#rich-text) |  | `true` | `true` |
| `initial` |  | Boolean | `false` | `false` | `true` |
| `on-true` | The text stored in the input when true. | String | `"true"` | `false` | `true` |
| `on-false` | The text stored in the input when false. | String | `"false"` | `false` | `true` |

```yml
# Example:
inputs:
  - type: bool
    key: input_bool
    label: "Bool Input"
    initial: false
    on-true: "true"
    on-false: "false"
    
  - type: ...
  # . . .
```


#### Input `number_range`:

| Option | Description | Type | Default | Required | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------:|:--------------------:|
| `key` | Can be `_`, letters, or digits. | String |  | `true` | `true` |
| `label` |  | [Rich Text](Expression#rich-text) |  | `true` | `true` |
| `width` | Within `[1, 1024]` | Integer | `200` | `false` | `true` |
| `label-format` | [Java string Format](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Formatter.html#syntax) is used for building the label. The first argument is the contents of the `label` field, the second argument is the current value. Instead of a format, this can be a translation component, as it is by default. By default, the component holds the format `"%s: %s"` (e.g. `"FOV: 90"`, as seen in settings), where arguments are passed to the format in order.</br></br>You could also use `%%` to display a (single) percentage sing. This is useful in case your `start`/`end` range is `[0, 100]` and you want the user to input a percentage, you could make the label display a percentage as such - `"%s: %s%%"`.</br></br>With the default format, if your `label` is empty, the label will still print something like `": 10"`. You can use a format such as `"%2$s"` to only select the second argument - the current value.  | String | `"options.generic_value"` | `false` | `true` |
| `start` |  | Float | `0` | `false` | `true` |
| `end` |  | Float | `0` | `false` | `true` |
| `initial` | Within `[start, end]`. | Float | `0` | `false` | `true` |
| `step` | Must be `null` (any step) or `> 0` (only allows jumping by `step`). | Float | `1` | `false` | `true` |

```yml
# Example:
inputs:
  - type: number_range
    key: input_number
    label: "Number Input"
    width: 200
    label-format: ""
    start: 0
    end: 100
    initial: 0
    step: 10
    
  - type: ...
  # . . .
```


#### Input `single_option`:

| Option | Description | Type | Default | Required | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------:|:--------------------:|
| `key` | Can be `_`, letters, or digits. | String |  | `true` | `true` |
| `label` |  | [Rich Text](Expression#rich-text) |  | `true` | `true` |
| `width` | Within `[1, 1024]` | Integer | `200` | `false` | `true` |
| `label-visible` |  | Boolean | `true` | `false` | `true` |
| `entries` | Entries must not be empty. | List of [Single Option Entries](#single-option-entry) |  | `true` |  |

```yml
# Example:
inputs:
  - type: single_option
    key: input_single
    label: "Single Option Input"
    width: 200
    entries:
      - id: first
        display: First
        initial: true
      - id: second
        display: Second
      # Could be collapsed too
      - {id: third, display: Third}
    
  - type: ...
  # . . .
```


##### Single Option Entry:

| Option | Description | Type | Default | Required | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------:|:--------------------:|
| `id` | Value to be sent on submit | String |  | `true` | `true` |
| `display` |  | [Rich Text](Expression#rich-text) |  | `false` | `true` |
| `initial` | Only one option may be initially selected. | Boolean | `false` | `false` | `true` |


#### Input `text`:

| Option | Description | Type | Default | Required | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------:|:--------------------:|
| `key` | Can be `_`, letters, or digits. | String |  | `true` | `true` |
| `label` |  | [Rich Text](Expression#rich-text) |  | `true` | `true` |
| `width` | Within `[1, 1024]` | Integer | `200` | `false` | `true` |
| `label-visible` |  | Boolean | `true` | `false` | `true` |
| `initial` | Must be within `max-length`. | String | `""` | `false` | `true` |
| `max-length` | Must be `> 0`. | Integer | `32` | `false` | `true` |
| `multiline-options` |  | [Text Multiline Options](#text-multiline-options) |  | `false` |  |

```yml
# Example:
inputs:
  - type: text
    key: input_text
    label: "Text Input"
    width: 200
    initial: ""
    max-length: 200
    
  - type: ...
  # . . .
```


##### Text Multiline Options:

| Option | Description | Type | Default | Required | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------:|:--------------------:|
| `max-lines` | Must be `null` or `> 0`. | Integer |  | `false` | `true` |
| `height` | Must be `null` or within `[1, 512]`. | Integer |  | `false` | `true` |



---
## Dialog Type:

| Option | Type | Required | Supports expressions |
|:-------|:----:|:--------:|:--------------------:|
| `type` | [`confirmation`](#type-confirmation), [`dialog_list`](#type-dialog_list), [`multi_action`](#type-multi_action), [`notice`](#type-notice), or [`server_links`](#type-server_links) | `true` | `false` |


### Type `confirmation`:

Two action buttons in the footer. By default, the exit action is the same as the `no` button's action.

![Dialog Confirmation](https://files.jasperlorelai.eu/magicspells/images/dialog_confirmation.png "Dialog Confirmation")

| Option | Type | Required |
|:-------|:----:|:--------:|
| `yes` | [Action Button](#action-button) | `true` |
| `no` | [Action Button](#action-button) | `true` |

```yml
dialog-type:
  type: confirmation
  yes:
    # ...
  no:
    # ...
```


### Type `dialog_list`:

![Dialog List](https://files.jasperlorelai.eu/magicspells/images/dialog_list.png "Dialog List")

| Option | Description | Type | Default | Required | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------:|:--------------------:|
| `dialogs` | List of [Namespaced IDs](https://minecraft.wiki/w/Identifier). Direct IDs should refer to a singular dialog, but IDs prefixed with `#` should refer to a [Dialog tag](https://minecraft.wiki/w/Dialog_tag_(Java_Edition)) (group of dialogs). Dialogs with their own Namespaced IDs can be registered by data packs or some PaperMC plugins. | List of Dialogs |  | `true` | `false` |
| `exit` |  | [Action Button](#action-button) |  | `false` |  |
| `columns` | Must be `> 0`. | Integer | `2` | `false` | `true` |
| `button-width` | Must be within `[1, 1024]`. | Integer | `150` | `false` | `true` |

```yml
dialog-type:
  type: dialog_list
  dialogs:
    - "some_plugin:some_dialog"
    - "#minecraft:quick_actions"
  exit: 
    # ...
```


### Type `multi_action`:

![Dialog List](https://files.jasperlorelai.eu/magicspells/images/dialog_multi_action.png "Dialog Multi Action")

A dialog with multiple scrollable action buttons.

| Option | Description | Type | Default | Required | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------:|:--------------------:|
| `actions` | Cannot be empty. | List of [Action Buttons](#action-button) |  | `true` |  |
| `exit` |  | [Action Button](#action-button) |  | `false` |  |
| `columns` | Must be `> 0`. | Integer | `2` | `false` | `true` |

```yml
dialog-type:
  type: multi_action
  actions:
    - label: "Action 1"
      tooltip: "Empty action"

    - label: "Action 2"
      action:
        type: ...
        # ...

    - label: "Action 3"
      tooltip: "Empty action"
    # ...
  exit:
    # ...
```


### Type `notice`:

![Dialog Notice](https://files.jasperlorelai.eu/magicspells/images/dialog_notice.png "Dialog Notice")

Single optional action button in the footer. By default, the exit action is the same as the `button`'s action.

| Option | Type | Required |
|:-------|:----:|:--------:|
| `button` | [Action Button](#action-button) | `false` |

```yml
dialog-type:
  type: notice
  button:
    # ...
```


### Type `server_links`:

A dialog with a scrollable list of [Server Links](#server-links). An optional `exit` button, which will be used for the dialog exit action too.

![Dialog Server Links](https://files.jasperlorelai.eu/magicspells/images/dialog_server_links.png "Dialog Server Links")

| Option | Description | Type | Default | Required | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------:|:--------------------:|
| `exit` |  | [Action Button](#action-button) |  | `false` |  |
| `columns` | Must be `> 0`. | Integer | `2` | `false` | `true` |
| `button-width` | Must be within `[1, 1024]`. | Integer | `150` | `false` | `true` |

```yml
dialog-type:
  type: server_links
  exit:
    # ...
```



---
## Action Button:

| Option | Description | Type | Default | Required | Supports expressions |
|:-------|:------------|:----:|:-------:|:--------:|:--------------------:|
| `label` |  | [Rich Text](Expression#rich-text) |  | `true` | `true` |
| `tooltip` |  | [Rich Text](Expression#rich-text) |  | `false` | `true` |
| `width` | Within `[1, 1024]` | Integer | `150` | `false` | `true` |
| `action` |  | [Button Action](#button-action) |  | `false` | `true` |


### Button Action:

| Option | Type | Required | Supports expressions |
|:-------|:----:|:--------:|:--------------------:|
| `type` | [`command_template`](#action-command_template), [`static_action`](#action-static_action), or [`custom_click`](#action-custom_click) | `true` | `false` |


---
#### Action `command_template`:

| Option | Description | Type | Required | Supports expressions |
|:-------|-------------|:----:|:--------:|:--------------------:|
| `template` | You must template a command using input `key`-s of your dialog `inputs` within `$(key)` (include the brackets). A command without any template arguments will fail. E.g. for `key: message` you can use `template: "say $(message)"`. | String | `true` | `true` |

```yml
button-option:
  label: "Button"
  action:
    type: command_template
    # . . .
```


---
#### Action `static_action`:

Put options within `static` section:

| Option | Type | Required | Supports expressions |
|:-------|:----:|:--------:|:--------------------:|
| `type` | [`open_url`](#static-action-open_url), [`run_command`](#static-action-run_command), [`suggest_command`](#static-action-suggest_command), [`copy_to_clipboard`](#static-action-copy_to_clipboard), or [`show_dialog`](#static-action-show_dialog) | `true` | `false` |

```yml
button-option:
  label: "Button"
  action:
    type: static_action
    static:
      type: ...
      # ...
```


##### Static Action `open_url`:

| Option | Type | Required | Supports expressions |
|:-------|:----:|:--------:|:--------------------:|
| `url` | String | `true` | `true` |


##### Static Action `run_command`:

| Option | Type | Required | Supports expressions |
|:-------|:----:|:--------:|:--------------------:|
| `command` | String | `true` | `true` |


##### Static Action `suggest_command`:

| Option | Type | Required | Supports expressions |
|:-------|:----:|:--------:|:--------------------:|
| `command` | String | `true` | `true` |


##### Static Action `copy_to_clipboard`:

| Option | Type | Required | Supports expressions |
|:-------|:----:|:--------:|:--------------------:|
| `text` | String | `true` | `true` |


##### Static Action `show_dialog`:

| Option | Type | Required | Supports expressions |
|:-------|:----:|:--------:|:--------------------:|
| `dialog` | [Namespaced ID](https://minecraft.wiki/w/Identifier) refering to a Dialog. | `true` | `true` |


---
#### Action `custom_click`:

Put options within `click` section:

| Option | Type | Required | Supports expressions |
|:-------|:----:|:--------:|:--------------------:|
| `type` | [`custom`](#click-custom) or [`spell`](#click-spell) | `true` | `false` |

```yml
button-option:
  label: "Button"
  action:
    type: custom_click
    click:
      type: ...
      # ...
```


##### Click `custom`:

Useful for other plugins being able to capture the action.

| Option | Description | Type | Required | Supports expressions |
|:-------|:------------|:----:|:--------:|:--------------------:|
| `id` |  | [Namespaced ID](https://minecraft.wiki/w/Identifier) | `true` | `true` |
| `additions` | SNBT formatted fields to be added to payload. | String | `false` | `true` |

```yml
type: custom_click
click:
  type: custom
  id: ms:my_spell/agree
```


##### Click `spell`:

| Option | Description | Type | Required | Supports expressions |
|:-------|:------------|:----:|:--------:|:--------------------:|
| `spell` |  | [Sub-spell](Spell-chaining#sub-spells) | `true` | `true` |
| `variables` | With this option, you can map values from user `inputs` to be stored in MS [[Variables]]. This is an optional list of `key` strings and `variable` variable names. The `key` must refer to a `key` from `inputs`. Bool and numeric `inputs` will resolve into `"true"`/`"false"` for string variable types, otherwise to a numeric output for numeric variable types (bool only to `0`/`1`). Textual `inputs` will only resolve into string values for string variables. | String List | `false` | `true` |

```yml
type: custom_click
click:
  type: spell
  spell: my_spell
  variables:
    # Expanded:
    - key: input_1
      variable: input_1
   # Or compacted works:
    - {key: input_2, variable: input_2}
```



---
<!--suppress HtmlDeprecatedAttribute -->
<div align="center">
    <h2><i>Magic without writing Java</i></h2>
    <h6><i>This is just some padding so that the header linking experience is better.</i></h6>
    <br>
    <img src="https://files.jasperlorelai.eu/magicspells/images/readme_icon.png" alt="MagicSpells Icon">
    <hr>
</div>
