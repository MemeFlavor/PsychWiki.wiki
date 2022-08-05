# Creating/Adding/Removing a Lua Sprite

### makeLuaSprite(tag:String, image:String, x:Float, y:Float)
Spawns a Lua Sprite with no animation, if you want to use Black screen with no texture, leave `image` a type `nil` and use `makeGraphic`

If another Lua Sprite that exists is already using the `tag`, it will be removed.

- `tag` - the sprite object's tag
- `image` - the image path, you must use `.png`
- `x` - X value
- `y` - Y value

### makeGraphic(obj:String, width:Int, height:Int, color:String)
Create a graphic with no texture!

- `obj` - the sprite object's tag
- `width` - the width of the image
- `height` - the height of the image
- `color` - the color, it must be a hex color

### makeAnimatedLuaSprite(tag:String, image:String, x:Float, y:Float)
Spawns a Lua Sprite that supports Animations

- `tag` - the sprite object's tag
- `image` - the image path, you must use `.png`
- `x` - X value
- `y` - Y value

### addLuaSprite(tag:String, front:Bool = false)
Adds a Lua Sprite with the specified `tag`

- `tag` - the sprite object's tag
- `front` - if `true` will spawn in front or `false` behind the characters.

### removeLuaSprite(tag:String, destroy:Bool = true)
Removes a Lua Sprite with the specified tag

- `tag` - The Lua Sprite's tag
- `destroy` - Specifies if you don't want to use the sprite anymore. Default value is `true` (Set to `false` if you want to re-add it later)