# Arena Setup

Setting up an arena is a multi-step process that involves building the map, placing spawnpoints and entities with the Mapper Toolkit, and finally defining the map region.

### Step 1: Get the Mapper Toolkit

The Mapper Toolkit is a collection of in-game items that allow you to place and manipulate all the necessary components of a Quake map. By executing `/quake map toolkit`, your inventory will be filled with tools for creating spawnpoints, item spawners, jumppads, portals, and more.

### Step 2: Build the Arena and Place Entities

With the toolkit in hand, you can now build your map and populate it with entities. It is crucial to place your spawnpoints *before* defining the map in the final step.

1.  Build the physical structure of your arena in a Minecraft world.
2.  Use the colored leather chestplate items from the toolkit to place spawnpoints. Right-click on a block to place an armor stand representing a spawn for that team (e.g., the red chestplate places a Red Team spawn). The direction the armor stand faces is the direction the player will spawn.
3.  Use the other items from the toolkit to place weapon spawners, health/armor pickups, powerups, CTF flags, etc. Simply right-click on a block with the desired item in hand.
4.  Use the Jumppad Tool and Portal Tool to add mobility options. See the "Using the Mapper Toolkit" section below for detailed instructions.

### Step 3: Define the Map Region

Once your arena is built and all spawnpoints and entities are in place, the final step is to define the map's boundaries with WorldEdit and register it with the plugin.

1.  Using WorldEdit, make a selection that encompasses the entire playable area of your map, including all the entities you've placed.
2.  Run the following command:
    `/quake map create <name> "<display_name>" <needed_players> <recommended_modes...>`
    -   `<name>`: A unique, internal name for the map (e.g., `q3dm17`).
    -   `"<display_name>"`: The name shown to players (e.g., "The Longest Yard"). Must be in quotes.
    -   `<needed_players>`: **(Note)** This is a legacy option from a removed matchmaking system. While still required by the command, its value does not currently affect gameplay. A value of `2` is recommended.
    -   `<recommended_modes...>`: A space-separated list of game modes for this map (e.g., `ffa tdm`). Valid modes: `ffa`, `tdm`, `ctf`.

    Executing this command will register the map and its boundaries. The armor stands you placed for spawnpoints will be removed and converted into functional spawn locations.

---

## Using the Mapper Toolkit

### Entity Tool (Blaze Rod)

The Entity Tool allows you to select, move, and delete any Quake entity (spawners, jumppads, etc.) after it has been placed.

-   Remove Entity (Left-Click): Aim at an entity and left-click to remove it.
-   Move Entity (Right-Click): Aim at an entity and right-click to "pick it up." The entity will be attached to your cursor. Right-click again on a block to place it in the new location.
-   Cancel Move (Left-Click while moving): If you have picked up an entity, left-click in the air or on a block to cancel the move without placing it.

### Jumppad Tool (Stick)

This tool allows you to create jumppads with a calculated trajectory.

-   Creating a new Jumppad:
    1.  Set Launch Point (Right-Click on block): Right-click on the block where the jumppad should be. You will be prompted to set the landing spot.
    2.  Set Landing Point (Right-Click on block): Go to the desired landing spot and right-click on a block. The tool will automatically calculate the trajectory and create the jumppad.
-   Editing an existing Jumppad:
    1.  Select Jumppad (Left-Click on Jumppad): Aim at an existing jumppad and left-click. You will be prompted to set a new landing spot.
    2.  Set New Landing Point (Right-Click on block): Right-click on the new destination block to update the jumppad's trajectory.
-   Adjusting Power (Mouse Wheel): Before setting a landing point (for a new or existing jumppad), you can scroll your mouse wheel while holding the tool to adjust the launch power. This is useful if the tool can't calculate a trajectory.
-   Cancel (Left-Click): During any step of creation or editing, left-click to cancel the operation.

### Portal Tool (Ender Pearl)

This tool works in a sequence to create and link portals. The usage workflow is the same as the Jumppad Tool.

-   Creating a new Portal:
    1.  Set Entrance (Right-Click on block): Right-click on the block where you want the portal entrance to be. You will be prompted to set the target.
    2.  Set Target (Right-Click on block): Go to the destination and right-click on a block to set the portal's exit point. The player's facing direction will be saved for the exit. A red line will visually indicate this exit direction, similar to the line shown in Minecraft's entity hitboxes (F3+B). The portal is now active.
-   Editing an existing Portal:
    1.  Select Portal (Left-Click on Portal): Aim at an existing portal entity and left-click. You will be prompted to set a new target.
    2.  Set New Target (Right-Click on block): Right-click on the new destination block to update the portal's target. A red line will visually indicate the new exit direction.
-   Cancel (Left-Click): During any step of creation or editing, left-click to cancel the operation.

---

## Managing Your Maps

-   `/quake map list`: Shows a list of all configured maps.
-   `/quake map remove <name>`: Deletes a map configuration.
-   `/quake map select <name>`: Creates a WorldEdit selection around the specified map, which is useful for making modifications.