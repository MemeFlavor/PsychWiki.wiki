Welcome to the Psych-Wiki the Unofficial Wiki!

# Recommended Tutorials
- [Basics of Coding](https://github.com/Meme1079/PsychWiki/wiki/Lua-Script-API:-Basics-of-Coding)
- [Callback Templates](https://github.com/Meme1079/PsychWiki/wiki/Lua-Script-API:-Callback-Templates)
- [Custom Texts & Sprite](https://github.com/Meme1079/PsychWiki/wiki/LUA-Script-API:-Custom-Texts-and-Sprite)
- [Value Setting & Getting Functions](https://github.com/Meme1079/PsychWiki/wiki/Lua-Script-API:-Value-Setting-and-Getting-Functions)
- [Variables](https://github.com/Meme1079/PsychWiki/wiki/Lua-Script-API:-Variables)

# Frequently Asked Questions

### Q: "I'm using the Downloaded Build, the Engine can't find the specific file!"
A: Make sure you've put the file inside mods/, not assets/

### Q: "How can I create a Custom Credits?"
A: create a credits.txt and put it in the `mods/data/` or `mods/My-Mod/data` folder, each line should look like this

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