# Creating/Adding/Removing a Lua Text

### makeLuaText(tag:String, text:String, width:Int, x:Float, y:Float)
Creates a Lua Text object on position x, y and a width with 'width'

- `tag` - The Lua Text's tag
- `text` - put anything in there
- `width` - width but i recommend putting it to `nil`
- `x` - x coordinate
- `y` - y coordinate

### addLuaText(tag:String)
removes a Lua Text off the stage

- `tag` - The Lua Text's tag
- `destroy` - Specifies if you don't want to use the sprite anymore. Default value is `true` (Set to `false` if you want to re-add it later)

***

# Set Texts

### setTextString(tag:String, text:String)
Sets text string at the specified tag

### setTextSize(tag:String, size:Int)
Sets text size at the specified tag

### setTextWidth(tag:String, width:Float)
Sets text width at the specified tag

### setTextBorder(tag:String, size:Int, color:Int)
Sets text border at the specified tag

### setTextColor(tag:String, color:String)
Sets text color at the specified tag

### setTextFont(tag:String, font:String)
Sets text font at the specified tag

### setTextItalic(tag:String, italic:Bool)
Sets text as italic or not based on the italic parameter

# Get Texts
### getTextString(tag:String)
Gets text object's text at the specified tag

### getTextSize(tag:String)
Gets text object's size at the specified tag

### getTextWidth(tag:String)
Gets text object's width at the specified tag

### getTextBorder(tag:String)
Gets text object's border at the specified tag

### getTextColor(tag:String)
Gets text object's color at the specified tag

### getTextFont(tag:String)
Gets text object's font at the specified tag

### getTextItalic(tag:String)
Gets text object's italic at the specified tag