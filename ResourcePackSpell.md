[Source Code](https://github.com/TheComputerGeek2/MagicSpells/blob/main/core/src/main/java/com/nisovin/magicspells/spells/targeted/ResourcePackSpell.java)

A targeted spell that sends a resourcepack request to the player.

| Option | Description | Default Value |
|---|---|---|
| `url` | Url of the resourcepack. | `null` |
| `hash` | Hash of the resourcepack. | `null` |
| `required` | Whether or not the resource pack should be required to join the server. If `true`, the client will be disconnected from the server when it declines to use the resource pack. | `false` |
| `prompt` |  The optional custom prompt message to be shown to client. | `""` |

