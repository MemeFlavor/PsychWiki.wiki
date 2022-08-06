# Running a script
There's six types of LUA Scripts you can run:

- `Stage Script` - it will only run if the song's stage has been set to the same as its name, it should have the same name as your stage's .json file and should be located inside mods/stages/
- `Note Type Script` - it will only run if the said Note Type is being used on the chart, it should be located inside mods/custom_notetypes/
An Event Script - it will only run if the said Event is being used on the chart, it should be located inside mods/custom_events/
- `Song Script` - they should be saved inside the song's chart folder, it will only run on this specific song, no matter the difficulty, stage or whatever else.
- `Character Script` - it will only be run if the specified character is used on the current song. You can use variables `dadName`, `boyfriendName` and `gfName` to check the current character used's name. (`if dadName == 'pico' then` for example)
- `Global Script` -  it should be saved in mods/Your-Mod-Name/scripts/, it will run in all songs/difficulties, with no exceptions.

# MOD FOLDER TEMPLATE
- [Mod Template](https://github.com/Meme1079/Psych-Wiki/raw/main/docs/modTemplate.zip)

# API Documentation
- [Basics of Coding](https://github.com/Meme1079/Psych-Wiki/wiki/Lua-Script-API:-Basics-of-Coding)
- [Variables](https://github.com/Meme1079/Psych-Wiki/wiki/Lua-Script-API:-Variables)
- [General Functions](https://github.com/Meme1079/Psych-Wiki/wiki/Lua-Script-API:-General-Functions)
- [Tweens and Timers](https://github.com/Meme1079/Psych-Wiki/wiki/Lua-Script-API:-Tweens-and-Timers)
- [Value Setting and Getting Functions](https://github.com/Meme1079/Psych-Wiki/wiki/Lua-Script-API:-Value-Setting-and-Getting-Functions)
- [Functions for Dialogues and Cutscenes](https://github.com/ShadowMario/Meme1079/Psych-Wiki/Lua-Script-API:-Functions-for-Dialogues-and-Cutscenes)
- [Custom Sprites/Objects](https://github.com/Meme1079/Psych-Wiki/wiki/Lua-Script-API:-Custom-Sprites-Functions)
- [Precaching Stuff](https://github.com/Meme1079/Psych-Wiki/wiki/Lua-Script-API:-Precaching-Functions)

# Example Scripts
### Basic
- [Example of Triggering an Event via Lua - Change Characters on Key Press/Precaching characters](https://github.com/Meme1079/Psych-Wiki/blob/main/ExampleScript/Basic/ChangeCharacterScript.lua)
- [Tween Example - Boyfriend gets bigger on his turn](https://github.com/Meme1079/Psych-Wiki/blob/main/ExampleScript/Basic/ScaleScript.lua)
- [Animated Sprite Example - Dad clone behind Dad that bops head on Beat hit](https://github.com/Meme1079/Psych-Wiki/blob/main/ExampleScript/Basic/AnimatedLuaSpriteScript.lua)
- [Dialogue Script - Drop this file + your dialogue.json in your Song's chart folder!](https://github.com/Meme1079/Psych-Wiki/blob/main/ExampleScript/Basic/DialogueExample.zip)
- [Video Example - Cutscene on Bopeebo (Story Mode)](https://github.com/Meme1079/Psych-Wiki/blob/main/ExampleScript/Basic/Video%20test.zip)
- [Example of a Custom Event - Opponent Fade](https://github.com/Meme1079/Psych-Wiki/blob/main/ExampleScript/Basic/Opponent%20Fade.zip)
- [Example of a Custom Note Type - Instakill Note](https://github.com/Meme1079/Psych-Wiki/blob/main/ExampleScript/Basic/CustomNote.zip)
- [Example of a Custom Stage - Copy of Week 1 Stage made fully in LUA](https://github.com/Meme1079/Psych-Wiki/blob/main/ExampleScript/Basic/ExampleStage.zip)
- [setPropertyFromClass - Changing Game Over Sprites/Sounds](https://github.com/Meme1079/Psych-Wiki/blob/main/ExampleScript/Basic/GameOverScript.lua)
### Advanced
- [WIP]