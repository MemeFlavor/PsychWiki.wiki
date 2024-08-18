# About
Languages are a system of communication that consists of speech, manual (signed), or written symbols. In version `1.0` pre-release of Psych Engine, it added support for languages to make more accessible to people who don't speak English. It uses a `lang` file or a language localization file to translate words and phrases to different languages without doing it hard-coded.

## Setting up
Firstly make a `lang` file that is relative to: `assets/shared/data` or `mods/data`. You can name this file anything you want but I'd recommend using the language code format for organization. For instance: `en-US` for english in USA; `en-CA` for english in Cananda; and `es` for spanish. Again it's your choice if you want to use this format or not.

> [!NOTE]
> _If both or more language localization file has the same file name, for instance: `pt_BR`. The others will override the main language localization file, it doesn't require the entire list of key elements and title._

Now that you're done setting up the language localization file. It's time for the next part which is translating every word and phrases. The first line of the file should include the title for the given language, let's say as an example the language is LOLCAT. So basically the title will be: `LOLCAT (US)`, bear in mind that the parenthesis is the country name shorten.

Example:
```lang
LOLCAT (US)
```

Lastly the content below the title should contain every key elements to translate. Basically they are elements on which text to translate, for instance: Pause Menus, Ratings, Achievements, and etc. There is already pre-existing list containing every key elements it can translate, just download this [`lang` file](https://cdn.discordapp.com/attachments/929801502829215745/1265069886632099972/en-US.lang?ex=66c272a4&is=66c12124&hm=fa2e9507bcc0bbb721fa0cf71aebe0cf93ff5b87200a852731795b479ba4f036&).

So simply copy and paste it, remove the key elements' text content, and replace it with the language you'll translate in. If you'd notice a number index surrounded by curly-braces <kbd>{}</kbd>. This is were missing values will be inserted in each index from the `values` argument derived at the `getPhrase()` in source-code or the `getTranslationPhrase()` function.

You can also add your own custom key elements to translate texts locally in a mod. You can also use indexes for inserting values if you're feeling a bit spicy on it.

Example:
```lang
LOLCAT (US)

// Gameplay
score_text: "SKOR: {1} | MISEZ: {2} | RATEEZ: {3}"
score_text_instakill: "SKOR: {1} | RATEEZ: {2}"
botplay: "CHEATIN MODE"
```

***

# Language Functions
### getFileTranslation(key:String)
Gets the key element from a language localization file or a `lang` file. If the key element isn't present inside the language localization file. It will return the receive `key` argument it recieves.

- `key` - The key element from the language localization file.

Example:
```lang
LOLCAT (US)

// Gameplay
score_text: "SKOR: {1} | MISEZ: {2} | ACCURACY: {3}"
score_text_instakill: "SKOR: {1} | ACCURACY: {2}"
botplay: "CHEATIN MODE"
```
```lua
function onCreate()
     debugPrint(getFileTranslation('botplay')) --> "CHEATIN MODE"
end
```

### getTranslationPhrase(key:String, ?defaultPhrase:String, ?values:Array<Dynamic> = null)
Gets the key element from a language localization file or a `lang` file. If the key element isn't present inside the language localization file. It will return from the `defaultPhrase` argument, if the argument is present.

- `key` - The key element from the language localization file.
- `defaultPhrase` - An optional parameter, The default word or phrase if the `key` argument value isn't present.
- `values` - An optional parameter, The amount of values to each insert from a index. This depends if key element's content has an index present or not.

Example:
```lang
LOLCAT (US)

// Gameplay
score_text: "SKOR: {1} | MISEZ: {2} | RATEEZ: {3}"
score_text_instakill: "SKOR: {1} | RATEEZ: {2}"
botplay: "CHEATIN MODE"
```
```lua
function onUpdateScore()
     local score_textPhrase = 'Score: {1} | Misses: {2} | Rating: {3}'
     local score_textValues = {score, misses, string.format('%.2f', math.floor(rating * 100))}
     local score_text = getTranslationPhrase('score_text', score_textPhrase, score_textValues)
     debugPrint(score_text) --> "SKOR: 0 | MISEZ: 0 | Rating: ?"
end
```