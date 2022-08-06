# Creating/Adding/Removing Sprite
### makeLuaSprite(tag:String, image:String, x:Float, y:Float)
Creates a sprite object with no animation and you must use `.png` format. And you want a black screen put `nil` on `image` and add `makeGraphic`

If another Lua Sprite that exists is already using the `tag`, it will be removed.

- `tag` - the sprite tag or object variable name
- `image` - the image path for the sprite object (relative to `mods/images`, `assets/images`, or `assets/shared/images`)
- `x` - the x-coordinate of the sprite object
- `y` - the y-coordinate of the sprite object

### makeAnimatedLuaSprite(tag:String, image:String, x:Float, y:Float)
Creates a Lua Sprite that supports Animations, and must have a `xml file` with it.

- `tag` - the sprite tag or object variable name
- `image` - the image path for the sprite object (relative to `mods/images`, `assets/images`, or `assets/shared/images`)
- `x` - the x-coordinate of the sprite object
- `y` - the y-coordinate of the sprite object

### addLuaSprite(tag:String, front:Bool)
Adds a sprite object to the game

- `tag` - the sprite tag or object variable name
- `front` - whether or not the sprite object gets added on top of the characters

### removeLuaSprite(tag:String, destroy:Bool)
Removes a sprite object from the game

- `tag` - the sprite tag or object variable name
- `destroy` - whether or not the sprite object should be fully removed, disallowing further use

***

# Creating/Adding/Removing Text
### makeLuaText(tag:String, text:String, width:Int, x:Float, y:Float)
Creates a text object with position `x`, `y`, and `width`. You must use a `.ttf` format.

- `tag` - the text tag or object variable name
- `text` - the text object will have
- `width` - the width of the text; setting it to 0 will automatically determine the width for you
- `x` - the x-coordinate of the object
- `y` - the y-coordinate of the object

### addLuaText(tag:String)
Adds a text object to the game

- `tag` - the text tag or oObject variable name

### removeLuaText(tag:String, destroy:Bool)
Removes a text object off the game

- `tag` - the text tag or object variable name
- `destroy` - whether or not the object will be fully destroyed, making it unable to be re-added

***

# Setting Text Properties
### setTextString(tag:String, text:String)
Set's the text string

- `tag` - the text tag or object variable name
- `text` - set the text object will have

### setTextSize(tag:String, size:Int)
Set's the text size

- `size` - set the size of the text

### setTextWidth(tag:String, width:Float)
Set's the text width

- `width` - set the width of the text

### setTextBorder(tag:String, size:Int, color:String)
Set's the text border

- `size` - set the size of the border
- `color` - set the color of the border, must be a hex color!

### setTextColor(tag:String, color:String)
Set's the text color

- `color` - set the color of the text, must be a hex color!

### setTextFont(tag:String, font:String)
Set's the text font you must have font in the `fonts` folder

- `font` - set the text font's

### setTextItalic(tag:String, italic:Bool)
Set's the text italic

- `italic` - set the italic text with a bool

# Getting Text Properties
### getTextString(tag:String)
Get's the text string

### setTextSize(tag:String)
Get's the text size

### setTextWidth(tag:String)
Get's the text width

### setTextBorder(tag:String)
Get's the text border

### setTextColor(tag:String)
Get's the text color

### setTextFont(tag:String, font:String)
Get's the text font