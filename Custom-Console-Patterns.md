# Creating Console Patterns
In order to create console patterns, you will need to use Data pack. Data packs allow you to add custom content to Minecraft, including custom console patterns.

## Step 1: Create a Patterns Folder within your Data Packs
Inside your namespace folder, create a new folder called ``patterns/console``. This folder will contain the JSON files that define your console patterns.

## Step 4: Create a JSON File
Inside the patterns folder, create a new JSON file with the name of the console the pattern ins intended for, a list will be shown at the bottom of this page. The name of the file should end with .json. The contents of the file should be formatted like this:

```JSON
[
    {
        "id": "yournamespace:pattern_id",
        "texture": "yournamespace:path/to/texture.png",
        "emissive": false,
        "name_component": "{\"color\":\"yellow\",\"text\":\"Corrupted\"}"
    }
]
```

### Emissive Textures
Want your console to glow a little in certain spaces?
Enabling "emissive" in your pattern entry will enable this feature - but there is a little more to it
You must supply a emissive texture, you do not need to add anything extra to your JSON and instead just need to create a texture that indicates which parts of the console should glow

If your texture location is `yournamespace:path/to/texture.png`, the mod will look at `yournamespace:path/to/texture_emissive.png`

### Name Component
The name uses Minecrafts Tellraw json format for this field, but you must escape the json format [here](https://www.freeformatter.com/json-escape.html) and you can create a tellraw json [here](https://minecraft.tools/en/json_text.php)

### Console Names
* factory
* crystal
* copper
* coral
* toyota
* victorian
* myst
* nuka
* initiative

### I have made a Datapack, but how does the mod see my textures?
In order to add your texture, you will need to create a Resource Pack that adds your Resource Pack entries

