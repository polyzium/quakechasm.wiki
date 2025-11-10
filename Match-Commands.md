# Match Commands

This page details the subcommands available under `/quake match`. These commands are used for creating, joining, managing, and getting information about Quake matches.

-   **Permission**: `quake.player` is the base permission for most match commands. Match owners have additional management permissions.

---

### `/quake match create <mode> <needPlayers> <mapName> [privacy] [password]`

-   **Description**: Creates a new player-hosted match.
-   **Arguments**:
    -   `<mode>`: The game mode for the match (`ffa`, `tdm`, `ctf`, `debug`).
    -   `<needPlayers>`: The number of players required for the match to start.
    -   `<mapName>`: The internal name of the map to play on.
    -   `[privacy]` (Optional): The privacy setting for the match. Can be `public`, `password`, or `invite_only`. Defaults to `public`.
    -   `[password]` (Optional): If the privacy is set to `password`, this is the password required to join.

---

### `/quake match join <index> [password]`

-   **Description**: Joins a match from the match list.
-   **Arguments**:
    -   `<index>`: The numerical index of the match from the `/quake match list` command.
    -   `[password]` (Optional): The password, if the match is password-protected.

---

### `/quake match leave`

-   **Description**: Leaves the match you are currently in.

---

### `/quake match list [--all]`

-   **Description**: Displays a list of all currently active and joinable matches.
-   **Arguments**:
    -   `--all` (Optional, `quake.admin` only): Shows all matches, including invite-only ones that you are not invited to.

---

### `/quake match info [index]`

-   **Description**: Shows detailed information about a match. If no index is provided, it shows info for the match you are currently in.
-   **Arguments**:
    -   `[index]` (Optional): The index of the match from the list to get info about.

---

## Match Management Commands

These commands can only be used by the owner of a match.

### `/quake match invite <player>`

-   **Description**: Invites a player to your match. Required for `invite_only` matches.
-   **Arguments**:
    -   `<player>`: The name of the player to invite.

### `/quake match uninvite <player>`

-   **Description**: Revokes a previously sent invitation.
-   **Arguments**:
    -   `<player>`: The name of the player to uninvite.

### `/quake match invites`

-   **Description**: Lists all players who have been invited to your match.

### `/quake match kick <player>`

-   **Description**: Kicks a player from your match.
-   **Arguments**:
    -   `<player>`: The name of the player to kick.

### `/quake match privacy <level>`

-   **Description**: Changes the privacy setting of your match.
-   **Arguments**:
    -   `<level>`: The new privacy level (`public`, `password`, `invite_only`).

### `/quake match password <new_password|--remove>`

-   **Description**: Sets or removes the password for your match. If a password is set, the privacy level is automatically changed to `password`.
-   **Arguments**:
    -   `<new_password>`: The new password for the match.
    -   `--remove`: Removes the password and sets the match privacy to `public`.

### `/quake match set <property> <value>`

-   **Description**: Changes a specific game rule or setting for the match.
-   **Arguments**:
    -   `<property>`: The name of the setting to change (e.g., `fraglimit`, `capturelimit`).
    -   `<value>`: The new integer value for the setting.

### `/quake match get [property]`

-   **Description**: Displays the current value of a specific match setting. If no property is provided, it lists all available settings and their current values.
-   **Arguments**:
    -   `[property]` (Optional): The name of the setting to view.