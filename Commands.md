# Commands

This page provides a reference for all the commands available in Quakechasm. The base command is `/quake`, which can also be accessed via the alias `/quakechasm`.

## Main Commands

These are the top-level subcommands available under `/quake`.

-   **`/quake reload`**
    -   **Permission**: `quake.admin`
    -   **Description**: Fully reloads the plugin. All ongoing matches and user states will be erased and reinitialized.

-   **`/quake entity <...>`**
    -   **Permission**: `quake.mapper`
    -   **Description**: Deprecated commands for map building. It is recommended to use the Mapper Toolkit instead (see [Arena Setup](./Arena-Setup.md)).

-   **`/quake map <...>`**
    -   **Permission**: `quake.mapper`
    -   **Description**: Commands related to map/arena building. See [Map Commands](./Map-Commands.md) for details.

-   **`/quake match <...>`**
    -   **Permission**: `quake.player`
    -   **Description**: Commands related to match management. See [Match Commands](./Match-Commands.md) for details.

-   **`/quake give <item>`**
    -   **Permission**: `quake.admin`
    -   **Description**: Gives the executing player a specific item or powerup for testing purposes.
    -   **Arguments**:
        -   `<item>`: The item to give. Can be one of `ammo`, `quad`, `protection`, or `regeneration`.

-   **Chat**
    -   **Permission**: `quake.player`
    -   **Description**: Quakechasm provides several chat channels to communicate with different groups of players. You can switch your default channel or use a prefix to send a one-time message to a specific channel.
    -   **Default Channel Command**: `/quake chat <channel>`
        -   Switches your default chat channel. All messages without a prefix will go here.
        -   `<channel>` can be `global`, `match`, `party`, or `team`.
    -   **Chat Prefixes**:
        -   `$` - Send a message to the **Global** channel (e.g., `$Hey guys`).
        -   `#` - Send a message to your current **Match** channel (e.g., `#Nice rail`).
        -   `@` - Send a message to your **Team** channel in a team-based match (e.g., `@Defend the base`).