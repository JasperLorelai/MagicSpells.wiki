Targeted spell. This spell causes major destruction at the target location by throwing blocks into the air. If you are concerned about players destroying your world, do NOT use this spell. This spell does NOT obey plugin restrictions such as WorldGuard. Again, this spell is VERY, VERY DESTRUCTIVE. Use at your own risk.

| Option | Description | Default Value |  
| ------------- | ------------- | ------------- |  
| horiz-radius | Horizontal radius | 3 | 
| vert-radius | Vertical radius | 3 | 
| velocity | Velocity | 0 | 
| velocity-type | Options: out, up, fountain, random, randomup, down, toward, away, none | none | 
| prevent-landing-blocks | If this is true, blocks will disappear rather than land on the ground. | false | 
| falling-block-damage | The amount of damage caused when a falling block lands on a player. | 0 | 
| block-types-to-throw | A list of block ids to throw. If this is not defined, it will throw all solid blocks except bedrock.	 | null | 
| block-types-to-remove | A list of block ids to remove completely. If this is not defined, it will remove all non-solid blocks. | null | 

Example:
````yaml
destroy:
    spell-class: ".targeted.DestroySpell"
    horiz-radius: 3
    vert-radius: 3
    velocity: 1
    velocity-type: fountain
````