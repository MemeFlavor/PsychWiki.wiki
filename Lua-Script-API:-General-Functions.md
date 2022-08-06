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

# Song Functions

### exitSong(skipTransition:Bool)
if set to `true` will exit the song

### restartSong(skipTransition:Bool)
Restarts the song if set to `true`

### loadSong(name:String, difficultyNum:Int)
Loads the song

- `name` - name of the song duh
- `difficulty` - difficulty of the song duh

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

### setRatingFC(value:String)
Sets the rating FC

### getScore()
Get the current song's score

### getMisses()
Get the current song's misses

### getHits()
Get the current song's hit total

### getHealth()
Get the current song's health

***

# Lua Exists

### luaSpriteExists(tag:String)
Checks if sprite exists

- `tag` - Lua Sprite tag or Object variable name

### luaTextExists(tag:String)
Checks if text exists

- `tag` - Lua Sprite tag or Object variable name

### luaSoundExists(tag:String)
Checks if sound exists

- `tag` - Lua Sprite tag or Object variable name

***

# Key Press Functions
### keyJustPressed(name:String)
Get if the key name just got pressed on the current frame.

Keys: `'left'`, `'down'`, `'up'`, `'right'`, `'accept'`, `'back'`, `'pause'`, `'reset'`, `'space'`

### keyPressed(name:String)
Get if the key name is being held on the current frame.

Keys: `'left'`, `'down'`, `'up'`, `'right'`, `'space'`

### keyReleased(name:String)
Get if the key name was released on the current frame.

Keys: `'left'`, `'down'`, `'up'`, `'right'`, `'space'`

### keyboardJustPressed(name:String)
Get if the key name just got pressed on the current frame.

`name` - any key you want but must be capitalize Example: `keyboardJustPressed('SHIFT')`

### keyboardPressed(name:String)
Get if the key name is being held on the current frame.

### keyboardReleased(name:String)
Get if the key name was released on the current frame.

***

# Mouse Click functions

### mouseClicked(name:String)
Get if the mouse button name just got pressed on the current frame. leave 'name' blank for left mouse

Buttons: `'left'`, `'right'`, `'middle'`

### mousePressed(name:String)
Get if the mouse button name is being held on the current frame.

Buttons: `'left'`, `'right'`, `'middle'`

### mouseReleased(name:String)
Get if the mouse button name was released on the current frame.

Buttons: `'left'`, `'right'`, `'middle'`

***

# Other Functions

### triggerEvent(name:String, arg1:String, arg2:String)
Triggers an event without you having to chart them.

- `name` - Event name on Chart Editor
- `arg1` - Value 1 on Chart Editor
- `arg2` - Value 2 on Chart Editor

### addLuaScript(path:String)
Loads another .lua script.

`path` - Path to LUA relative to the base folder

### removeLuaScript(path:String)
removes the loaded .lua script.

`path` - Path to LUA relative to the base folder

### addHaxeLibrary(libName:String, ?libPackage:String = '')
Adds a library variable into the interperter

Library: `'FlxG'`, `'FlxSprite'`, `'FlxCamera'`, `'FlxTween'`, `'FlxEase'`, `'PlayState'`, `'game'`, `'Paths'`, `'Conductor'`, `'ClientPrefs'`, `'Character'`, `'Alphabet'`, `'FlxRuntimeShader'`, `'ShaderFilter'`, `'StringTools'`, `'setVar'`, and `'getVar'`

### runHaxeCode(codeToRun:String)
It runs string as a hscript, you must use `[[]]`

### setHealthBarColors(leftHex:String, rightHex:String)
Changes the health colors on the health bar

- `leftHex` - The opponent health bar color
- `rightHex` - The player health bar color

### setTimeBarColors(leftHex:String, rightHex:String)
Changes the Time bar colors

- `leftHex` - The color thats filling up the time bar
- `rightHex` - The background of the time bar

### getColorFromHex(color:String)
Get the color decimal ID from an Hexadecimal value (color).

Example: To get orange, you should use `getColorFromHex('FF7800')` or `getColorFromHex('0xFFFF7800')`

### getSongPosition()
Returns the current song position. Shortcut to `getPropertyClass('Conductor', 'songPosition')`

***

# Randomizers
### getRandomInt(min:Int, max:Int)
It randomizes the Int

- `min` - start
- `max` - end

### getRandomFloat(min:Int, max:Int)
It randomizes the Float

### getRandomBool(chance:Float = 50)
It randomizes the chance being `true`

- `chance` - put any number here

***

# Camera Functions

### cameraShake(camera:String, intensity:Float, duration:Float)

- `camera` - "game", "hud" or "other"
- `intensity` - How far away should it shake, recommended value is `0.05`
- `duration` - Time duration for it to shake

### cameraSetTarget(target:String)
Makes the camera focus on a specific target

- `target` - Target can be either boyfriend or dad
### cameraFlash(camera:String, color:String, duration:Float,forced:Bool)

- `camera` - "game", "hud" or "other"
- `color` - color of flash
- `duration` - Time duration for it to flash
- `forced` - restarts flash or not

### cameraFade(camera:String, color:String, duration:Float,forced:Bool)
- `camera` - "game", "hud" or "other"
- `color` - color of fade
- `duration` - Time duration for it to fade
- `forced` - restarts fade or not

***

# Debug Functions
### debugPrint(text1, text2, text3, text4, text5)
- Prints a debug message on the top-left corner of the screen
- All values are optional
- You can have up to 5 values to be printed.

Example: `debugPrint("Current boyfriend character: ", getProperty("boyfriend.curCharacter"));`

This will print the following message: `Current boyfriend character: bf`

### close(printMessage:Bool)
Stops your script in the next 100 miliseconds. 

And must be used in a `Stage script` because it won't be used

`printMessage` - Wether you want a warning to show on the top-left corner of the screen or not
