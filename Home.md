Welcome to the Psych-Wiki the Unofficial Wiki!

# Frequently Asked Questions
### Q: "I'm using the Downloaded Build, the Engine can't find the specific file!"
A: Make sure you've put the file inside `mods/`, not `assets/`

### Q: "How can I do something in Menu/Freeplay/StoryMode in Lua?"
A: You can't, you need to do that in source (Haxe)

### Q: "How can I learn Lua or Haxe?"
A1: [For Lua, Here read this](https://github.com/Meme1079/PsychWiki/wiki/Lua-Coding-Docs:-Basics-of-Coding)<br/>
A2: [For Haxe, Here read this](https://haxe.org/manual/introduction-what-is-haxe.html)

### Q: "Where is Dialogue & Cutscene Functions & Precaching Functions Page?" 
A1: [For Dialogue & Cutscene Functions, Moved to here](https://github.com/Meme1079/PsychWiki/wiki/Lua-Script-API:-General-Functions#:~:text=Dialogues/Cutscene%20Functions)<br/>
A2: [For Precaching Functions, Moved to here](https://github.com/Meme1079/PsychWiki/wiki/Lua-Script-API:-Object-Functions#:~:text=Precaching%20Functions)

### Q: "How do I make a Custom Events/Notes/Character/Weeks?"
A: [All of them are here](https://github.com/Meme1079/PsychWiki/wiki/Lua-Script-API#:~:text=Precaching%20Stuff-,Example%20Scripts,-Basic)

### Q: "How do I make Custom Credits?"
`name::iconname::description::link::color`

for a title, just have the name

Example:

```txt
Main Credits
Shadow Mario::shadowmario::Main Programmer of Psych Engine::https://twitter.com/Shadow_Mario_::0xFFFFDD33
BBPanzu::bb-panzu::Assistant Programmer of Psych Engine::https://twitter.com/bbsub3::0xFFFFDD33
```