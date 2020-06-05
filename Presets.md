# Presets: An explaination
Presets are lists of mods and other presets designed to make downloading mods with NCFD quick and simple.

There are several example Presets defined in `presets.json`, but if you're still stuck, here's a quick rundown of how they work.

# Initial Declaration
Presets are to be defined in the `presets.json` file in the root directory. They are defined within the `presets` object, below the various types of categories. The key of the Preset object is the name of the preset. Preset objects contain the following data:

| Key         | Description                                                 | Expected value type |
|-------------|-------------------------------------------------------------|---------------------|
| version     | The preset version                                          | String              |
| mcversion   | The Minecraft version the preset is designed for            | String              |
| description | A one-line description of the Preset                        | String              |
| mods        | An Array containing mod names to download                   | String[]            |
| presets     | An Array containing additional Preset names to download     | String[]            |

# Tagging your Presets
Presets should be "tagged" using the category system found within `presets.json`. Simply put the preset name within the tag array.

# An example preset
```JSON
"example": {
    "version": "1.0.0",
    "mcversion": "1.12.2",
    "description": "An example preset for the Wiki",
    "mods": [
        "just enough items",
        "the one probe"
    ],
    "presets": []
}
```