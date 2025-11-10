# Map Commands

This page details the subcommands available under `/quake map`. These commands are used for creating, managing, and interacting with Quake arenas.

-   **Permission**: `quake.mapper` is required for all map commands.

---

### `/quake map create <name> "<display_name>" <needed_players> <recommended_modes...>`

-   **Description**: Creates a new map from your current WorldEdit selection. This command scans the selection for spawnpoint armor stands, registers the map's boundaries, and saves it.
-   **Arguments**:
    -   `<name>`: A unique, internal name for the map (e.g., `arena1`).
    -   `"<display_name>"`: The name that will be shown to players in menus and lists (e.g., `"My First Arena"`). Must be enclosed in quotes.
    -   `<needed_players>`: **(Legacy)** The minimum number of players required to start a match. This value is no longer used but is still required. A value of `2` is recommended.
    -   `<recommended_modes...>`: A space-separated list of game modes suitable for this map (e.g., `ffa tdm`). Valid modes are `ffa`, `tdm`, and `ctf`.

---

### `/quake map remove <name>`

-   **Description**: Deletes a map configuration from the plugin. This does not modify the world itself.
-   **Arguments**:
    -   `<name>`: The internal name of the map to remove.

---

### `/quake map list`

-   **Description**: Displays a list of all currently configured maps, showing their internal name, world, and boundary coordinates.

---

### `/quake map select <name>`

-   **Description**: Automatically creates a WorldEdit selection that encompasses the entire region of the specified map. This is useful for quickly selecting an arena for modification.
-   **Arguments**:
    -   `<name>`: The internal name of the map to select.

---

### `/quake map toolkit`

-   **Description**: Gives you a full set of the Mapper Toolkit items. These tools are used to place spawnpoints, spawners, and other entities within your arena. See the [Arena Setup](./Arena-Setup.md) guide for detailed usage instructions.