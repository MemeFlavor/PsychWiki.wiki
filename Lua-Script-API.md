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
- [Example of Triggering an Event via Lua - Change Characters on Key Press/Precaching characters](https://github.com/Meme1079/Psych-Wiki/files/9275253/ChangeCharacterScript.zip)
- [Tween Example - Boyfriend gets bigger on his turn](https://github.com/Meme1079/Psych-Wiki/files/9275256/ScaleScript.zip)
- [Animated Sprite Example - Dad clone behind Dad that bops head on Beat hit](https://github.com/Meme1079/Psych-Wiki/files/9275257/AnimatedLuaSpriteScript.zip)
- [Dialogue Script - Drop this file + your dialogue.json in your Song's chart folder!](https://github.com/Meme1079/Psych-Wiki/files/9275258/DialogueExample.zip)
- [Video Example - Cutscene on Bopeebo (Story Mode)](https://github.com/Meme1079/Psych-Wiki/files/9275262/Video.test.zip)
- [Example of a Custom Event - Opponent Fade](https://github.com/Meme1079/Psych-Wiki/files/9275266/Opponent.Fade.zip)
- [Example of a Custom Note Type - Instakill Note](https://github.com/Meme1079/Psych-Wiki/files/9275274/CustomNote.zip)
- [Example of a Custom Stage - Copy of Week 1 Stage made fully in LUA](https://github.com/Meme1079/Psych-Wiki/files/9275278/ExampleStage.zip)
- [setPropertyFromClass - Changing Game Over Sprites/Sounds](https://github.com/Meme1079/Psych-Wiki/files/9275283/setPropertyFromClass.zip)

### Advanced
- [Play with your Mouse instead of Arrow Keys](https://github.com/Meme1079/Psych-Wiki/files/9275290/MOUSE.PLAY.SCRIPT.zip)
- [NPS added to `scoreTxt`](https://github.com/Meme1079/Psych-Wiki/files/9275317/NPS.zip)

 