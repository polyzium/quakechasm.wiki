# Configuration and Localization

This page provides details on how to configure the Quakechasm plugin and customize its language files.

## Main Configuration (`config.json`)

The main configuration file, `config.json`, is located in the plugin's data folder (`/plugins/Quakechasm/config.json`). It allows you to configure the core aspects of the plugin.

```json
{
  "locale": {
    "fallback": "en_US"
  },
  "lobby": {
    "world": "world",
    "x": 0.0,
    "y": 64.0,
    "z": 0.0,
    "yaw": 0.0,
    "pitch": 0.0
  },
  "player": {
    "walkSpeed": 0.4
  }
}
```

### `locale`

-   **`fallback`**: The default language to use if a player's client language is not available. The default is `en_US`.

### `lobby`

This section defines the location where players are sent when they are not in a match.

-   **`world`**: The name of the world for the lobby.
-   **`x`**, **`y`**, **`z`**: The coordinates for the lobby spawn point.
-   **`yaw`**, **`pitch`**: The direction players will face when spawning in the lobby.

### `player`

-   **`walkSpeed`**: The default walk speed for players in the lobby. The default value of `0.4` is twice the normal Minecraft walk speed.

## Localization (Language Files)

Quakechasm supports multiple languages through the use of JSON language files. The default language files (`lang_en_US.json` and `lang_ru_RU.json`) can be found inside the plugin's JAR archive file.

To customize the plugin's text, you can create your own language files in the plugin's data folder (`/plugins/Quakechasm/`).

### Creating a Custom Language File

1. Open the Quakechasm JAR file with an archive tool (like 7-Zip or WinRAR) and extract the `lang_en_US.json` file.
2. Rename the file to match the locale you want to create (e.g., `lang_es_ES.json` for Spanish). A list of valid locale codes can be found [here](https://minecraft.wiki/w/Language#Available_languages).
3. Open the new file in a text editor and translate the string values to your desired language. The keys (the strings on the left) must remain unchanged.
4. Place the translated file into the `/plugins/Quakechasm/` directory on your server.
5. If you want this to be the default language for all players, change the `fallback` value in `config.json` to your new locale (e.g., `"fallback": "es_ES"`).

Players will automatically see the language that matches their Minecraft client's language setting, provided a corresponding `lang_xx_XX.json` file exists on the server. If their client's language is not available, they will see the `fallback` language specified in the config.