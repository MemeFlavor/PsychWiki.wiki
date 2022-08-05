# Character Functions

### characterPlayAnim(character:String, anim:String, forced:Bool = false)

- `character` - Can be `boyfriend`, `dad` or `gf`
- `anim` - Animation name to be played
- `forced` - Can be either `true` or `false`, if set to `true`, it will force the animation to reset if the current animation is the same as the animation to play

### characterDance(character:String)
Makes character do the idle dance

- `character` - Can be `boyfriend`, `dad` or `gf`

### getCharacterX(type:String)
Gets the general X position of a character from the `type`

- `type` - Can be `boyfriend`, `dad` or `gf`

### getCharacterY(type:String)
Gets the general Y position of a character from the `type`

- `type` - Can be `boyfriend`, `dad` or `gf`

### setCharacterX(type:String)
Sets the general X position of a character from the `type`, this will also move all precached characters from the same type into the position you want

- `type` - Can be `boyfriend`, `dad` or `gf`

### setCharacterY(type:String)
Sets the general Y position of a character from the `type`, this will also move all precached characters from the same type into the position you want

- `type` - Can be `boyfriend`, `dad` or `gf`
