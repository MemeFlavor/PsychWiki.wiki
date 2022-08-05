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

***

# Score/Accuracy Functions

### addScore(value:Int = 0)
Adds `value` to the current song's score and recalculates rating

### addMisses(value:Int = 0)
Adds `value` to the current song's misses total and recalculates rating

### addHits(value:Int = 0)
Adds `value` to the current song's notes hit total and recalculates rating

### addHealth(value:Float = 0)
Adds `value` to the current song's health total and recalculates rating

### setScore(value:Int = 0)
Set the current song's score to `value` and recalculates rating

### setMisses(value:Int = 0)
Set the current song's misses to `value` and recalculates rating

### setHits(value:Int = 0)
Set the current song's hit total to `value` and recalculates rating

### setHealth(value:Int = 0)
Set the current song's health total to `value` and recalculates rating

### setRatingPercent(value:Float)
Sets the rating percent in case you want to do your own rating calculation.

- `value` - Should go from `0` to `1` but can actually be whatever value you want, but it's kinda stupid to get out of the base values.

### setRatingString(value:String)
Sets the rating name to `value` in case you want to do your own rating calculation.

### getScore()
Get the current song's score

### getMisses()
Get the current song's misses

### getHits()
Get the current song's hit total

### getHealth()
Get the current song's health