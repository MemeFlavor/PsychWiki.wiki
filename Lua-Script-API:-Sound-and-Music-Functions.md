# Start Sound/Music
### playMusic(sound:String, volume:Float = 1, loop:Bool = false)
plays a music (Must be `.OGG`)

- `sound` - File name (Should be located in mods/music/ or assets/music/)
- `volume` - Optional value, volume percent goes from 0 to 1. Default value: 1
- `volume` - Optional value, if the music should loop indefinitely. Default value: false

### playSound(sound:String, volume:Float = 1, ?tag:String)
plays a music (Must be `.OGG`)

- `sound` - File name (Should be located in mods/sounds/ or assets/sounds/)
- `volume` - Optional value, volume percent goes from 0 to 1. Default value: 1
- `tag` - (Optional) Should only be used if you want to pause, resume, change the time, volume or fade in/out your sound, if you don't want to use it, don't include a third value.

# Control Sound/Music
### stopSound(tag:String)
This function will stop the sound AND remove it permanently!

- `tag` - Sound tag

### pauseSound(tag:String)

- `tag` - Sound tag

### resumeSound(tag:String)

- `tag` - Sound tag
Example: Using playSound('confirmMenu', 0.5) will play the menu "Accept" sound with 50% volume

# Fade in/out
### soundFadeIn(tag:String, duration:Float, fromValue:Float = 0, toValue:Float = 1)
The sound will fade in on the start of the sound

- `tag` - Sound tag, leave this field empty if you want to do a fade in on the Background music instead
- `duration` - The time it takes for the volume to go from fromValue to toValue
- `fromValue` - Starting value. Default value is 0
- `toValue` - End value. Default value is 1

### soundFadeOut(tag:String, duration:Float, toValue:Float = 0)
The sound will fade out on the end of the sound

- `tag` - Sound tag, leave this field empty if you want to do a fade out on the Background music instead
- `duration` - The time it takes for the volume to go from the starting volume to toValue
- `toValue` - End value. Default value is 0

### soundFadeCancel(tag:String)
It cancel the fade

- `tag` - Sound tag, leave this field empty if you want cancel the Background music's fade in/out instead

### musicFadeIn(tag:String, duration:Float, fromValue:Float = 0, toValue:Float = 1)
The music will fade in on the start of the music

- `tag` - Music tag, leave this field empty if you want to do a fade in on the Background music instead
- `duration` - The time it takes for the volume to go from fromValue to toValue
- `fromValue` - Starting value. Default value is 0
- `toValue` - End value. Default value is 1

### musicFadeOut(tag:String, duration:Float, toValue:Float = 0)
The music will fade out on the end of the music

- `tag` - Music tag, leave this field empty if you want to do a fade out on the Background music instead
- `duration` - The time it takes for the volume to go from the starting volume to toValue
- `toValue` - End value. Default value is 0

# Getters/Setters
### setSoundVolume(tag:String, value:Float)
Set's the sound volume

- `tag` - Sound tag, leave this field empty if you want change the Background music's volume instead
- `value` - Goes from 0 to 1.

### getSoundVolume(tag:String)
Get's the current sound volume

- `tag` - Sound tag, leave this field empty if you want get the Background music's volume instead

### setSoundTime(tag:String, value:Float)
Sets the current sound's position in miliseconds

- `tag` - Sound tag
- `value` - New position
Note: Value 5000 = 5 seconds

### getSoundTime(tag:String)
Gets the current sound's position in miliseconds

- `tag` - Sound tag