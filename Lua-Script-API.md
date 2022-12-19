# Running a script
They're six types of LUA Scripts you can run:

1. `Stage Script` - It will only run if the song's stage has been set to the same as its name, it should have the same name as your stages `json` file and should be located inside `mods/stages/` folder.
2. `NoteType Script` - It will only run if the said Note Type is being used on the chart, it should be located inside `mods/custom_notetypes/` folder.
3. `Event Script` - It will only run if the said Event is being used on the chart, it should be located inside `mods/custom_events/` folder.
4. `Song Script` - They should be saved inside the songs chart folder, it will only run on this specific song, no matter the difficulty, stage or whatever else.
5. `Character Script` - It will only be run if the specified character is used on the current song. You can use variables `dadName`, `boyfriendName` and `gfName`.
6. `Global Script` - It should be saved in `mods/Your-Mod-Name/scripts/` folder, it will run in all `songs/difficulties`, with no exceptions.

# MOD FOLDER TEMPLATE
- [Mod Template](https://github.com/Meme1079/PsychWiki/files/10008997/modTemplate.zip)

# API Documentation
- [Basics of Coding](https://github.com/Meme1079/PsychWiki/wiki/Lua-Script-API:-Basics-of-Coding)
- [Callback Templates](https://github.com/Meme1079/PsychWiki/wiki/Lua-Script-API:-Callback-Templates)
- [Control Functions](https://github.com/Meme1079/PsychWiki/wiki/Lua-Script-API:-Control-Functions)
- [Custom Sprites & Texts Functions](https://github.com/Meme1079/PsychWiki/wiki/LUA-Script-API:-Custom-Sprites-&-Texts-Functions)
- [Dialogues & Cutscenes Functions](https://github.com/Meme1079/PsychWiki/wiki/Lua-Script-API:-Dialogues-&-Cutscenes-Functions)
- [General Functions](https://github.com/Meme1079/PsychWiki/wiki/Lua-Script-API:-General-Functions)
- [Object Functions](https://github.com/Meme1079/PsychWiki/wiki/Lua-Script-API:-Object-Functions)
- [Precaching Functions](https://github.com/Meme1079/PsychWiki/wiki/Lua-Script-API:-Precaching-Functions)
- [Shader Functions](https://github.com/Meme1079/PsychWiki/wiki/Lua-Script-API:-Shader-Functions)
- [Sound & Music Functions](https://github.com/Meme1079/PsychWiki/wiki/Lua-Script-API:-Sound-&-Music-Functions)
- [Tweens & Timers Functions](https://github.com/Meme1079/PsychWiki/wiki/Lua-Script-API:-Tweens-&-Timers-Functions)
- [Value Setting & Getting Functions](https://github.com/Meme1079/PsychWiki/wiki/Lua-Script-API:-Value-Setting-&-Getting-Functions)
- [Variables](https://github.com/Meme1079/PsychWiki/wiki/Lua-Script-API:-Variables)

# Example Scripts
### Basic
- [Control Function & Text Example - Checks the button being pressed](https://github.com/Meme1079/PsychWiki/files/10255885/Control.Function.Text.Example.zip)
- [Custom NoteType Example - InstaKill Note](https://github.com/Meme1079/PsychWiki/files/10255886/Custome.NoteType.Example.zip)
- [Custom Substate Example - Creates a Custome Substate that pause before playing a song (Created By: Shadow Mario)](https://github.com/Meme1079/PsychWiki/files/10255887/Custome.Substate.Example.zip)
- [Precaching Example - Changes the character when pressing the notes](https://github.com/Meme1079/PsychWiki/files/10255888/Precaching.Example.zip)
- [Shader Example - Adds a funny shader on the image with Haxe (Created By: Raltyro)](https://github.com/Meme1079/PsychWiki/files/10255890/Shader.Example.zip)
- [Tween Example - When retrying boyfriend shrinks](https://github.com/Meme1079/PsychWiki/files/10255895/Tween.Example.zip)
- [Video Example - Morshu](https://github.com/Meme1079/PsychWiki/files/10255897/Video.Example.zip)

### Advanced
- [Play with your Mouse instead of Arrow Keys](https://github.com/Meme1079/Psych-Wiki/files/9275290/MOUSE.PLAY.SCRIPT.zip)
- [NPS added to `scoreTxt`](https://github.com/Meme1079/Psych-Wiki/files/9275317/NPS.zip)

 