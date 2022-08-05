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
- [WIP]
### Advanced
- [WIP]