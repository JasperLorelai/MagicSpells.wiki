[**Source Code**](https://github.com/TheComputerGeek2/MagicSpells/blob/master/src/com/nisovin/magicspells/spells/instant/ConjureBookSpell.java)
# Conjure Book Spell

Function: A spell that allows you to conjure pre-formatted books

#### Configuration:

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| add-to-inventory | Spawn item in inventory or not | true |  
| pickup-delay | If `add-to-inventory` is false, in ticks how long until the item can be picked up | 0 |  
| title | Title of the book, can use color codes if presented within speechmarks (see below) | Book |  
| author | The author of the book (Who created it) | Steve |  
| pages | The amount of pages the book contains | n/a (must be assigned int value) |  
| lore | The lore of the item | n/a (if no lore wanted, remove option)|  
| gravity |If `add-to-inventory` is false, whether or not the book will remain suspended (note if disabled, book will float above caster)| true |

Example:
````yaml
conjurebookspell:
    spell-class: ".instant.ConjureBookSpell"
    add-to-inventory: true
    pickup-delay: 10 
    title: Book 
    author: Big Meli
    pages: 1
    lore:
        - "Book created by Big Meli"
    gravity: true
````
````yaml
conjurebookspellcolor:
    spell-class: ".instant.ConjureBookSpell"
    add-to-inventory: true
    pickup-delay: 10 
    title: "&e&lAncient Book"
    author: "&e&lBig Meli"
    pages: 1
    lore:
        - "&eBook created by &lBig Meli"
    gravity: true
````