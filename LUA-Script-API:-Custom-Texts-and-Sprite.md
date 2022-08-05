# Creating/Adding/Removing Sprite
### makeLuaSprite(tag:String, image:String, x:Float, y:Float)
Spawns a sprite object with no animation and you must use `.png` format. And you want a black screen put `nil` on `image` and add `makeGraphic`

If another Lua Sprite that exists is already using the `tag`, it will be removed.

- `tag` - the sprite object's tag
- `image` - the image path for the sprite object (relative to `mods/images`, `assets/images`, or `assets/shared/images`)
- `x` - the x-coordinate of the sprite object
- `y` - the y-coordinate of the sprite object

### makeGraphic(tag:String, width:Int, height:Int, color:String)
Spawns a graphic with no image

- `tag` - the sprite object's tag
- `width` - the width of the sprite object
- `height` - the height of the sprite object
- `color` - the color of the sprite object, must be a hex color!

### makeAnimatedLuaSprite(tag:String, image:String, x:Float, y:Float)
Spawns a Lua Sprite that supports Animations, and must have a `xml file` with it.

- `tag` - the sprite object's tag
- `image` - the image path for the sprite object (relative to `mods/images`, `assets/images`, or `assets/shared/images`)
- `x` - the x-coordinate of the sprite object
- `y` - the y-coordinate of the sprite object

### addLuaSprite(tag:String, front:Bool)
adds a sprite object to the game

- `tag `- the sprite object's tag
- `front` - whether or not the sprite object gets added on top of the characters

### removeLuaSprite(tag:String, destroy:Bool)
removes a sprite object from the game

- `tag` - the sprite object's tag
- `destroy` - whether or not the sprite object should be fully removed, disallowing further use

***

# Creating/Adding/Removing Text
### makeLuaText(tag:String, text:String, width:Int, x:Float, y:Float)
Creates a text object with position x, y, and width width

- `tag` - the text object's tag
- `text` - the text the object will have
- `width` - the width of the text; setting it to 0 will automatically determine the width for you
- `x` - the x-coordinate of the object
- `y` - the y-coordinate of the object

### addLuaText(tag:String)
adds a text object to the game

- `tag` - the text object's tag

### removeLuaText(tag:String, destroy:Bool)
removes a text object off the game

- `tag` - the text object's tag
- `destroy` - whether or not the object will be fully destroyed, making it unable to be re-added

***

# Setting Text Properties
### setTextString(tag:String, text:String)
set's the text string

- `tag` - the text object's tag
- `text` - set the text the object will have

### setTextSize(tag:String, size:Int)
set's the text size

- `size` - set the size of the text

### setTextWidth(tag:String, width:Float)
set's the text width

- `width` - set the width of the text

### setTextBorder(tag:String, size:Int, color:String)
set's the text border

- `size` - the size of the border
- `color` - the color of the border, must be a hex color!

### setTextColor(tag:String, color:String)
set's the text color

- `color` - the color of the border, must be a hex color!

### setTextFont(tag:String, font:String)
set's the text font you must have font in the `fonts` folder

- `font` -  the text font's

### setTextItalic(tag:String, italic:Bool)
set's the text italic

- `italic` - if set to `true` it will make it `italic`

# Getting Text Properties
### getTextString(tag:String)
get's the text string

### setTextSize(tag:String)
get's the text size

### setTextWidth(tag:String)
get's the text width

### setTextBorder(tag:String)
get's the text border

### setTextColor(tag:String)
get's the text color

### setTextFont(tag:String, font:String)
get's the text font you must have font in the `fonts` folder