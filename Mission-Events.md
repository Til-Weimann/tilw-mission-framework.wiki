# The concept

A **mission event** is an event that can occur during a mission based on some conditions.
It can represent almost anything, for example victory for a faction or the spawning of a QRF.

Mission events, created in the properties of the framework entity, have the following attributes:
- **Event name:** Optional name of the event, this could e. g. be "US Victory" or "Spawn QRF".
- **Event instructions:** An events instructions define what happens when the event runs. For example ending the game, displaying a message or spawning AI.
- **Event condition:** The condition term defines under what circumstances the event will occur.


# Event Instructions

When the condition of a **mission event** is met, its instructions are executed after a set delay.
These are many types of instructions:

## Instruction List

| Instruction | Description |
| --- | --- |
| `TILW_BaseInstruction` | Base class for other instructions, providing the shared delay parameter - not useful for MM.
| `TILW_EndGameInstruction` | Ends the gamemode with a victory/defeat/etc. for the specified faction.
| `TILW_SendMessageInstruction` | Displays a hint message to all players, or optionally only to specified factions.
| `TILW_SpawnPrefabInstruction` | Spawns the given prefab at the location of another entity, referenced by name.
| `TILW_SpawnGroupInstruction` | Based on the SpawnPrefabInstruction, has an additional parameter for adding initial waypoints.
| `TILW_SpawnVehicleInstruction` | Based on the SpawnPrefabInstruction, has additional parameters for spawning vehicle crew and assigning WPs.
| `TILW_AssignWaypointsInstruction` | Adds existing waypoints to existing AI groups, both referenced by name. Optionally, clears already assigned waypoints.
| `TILW_DeleteEntitiesInstruction` | Deletes existing entities by name, together with any children in their hierarchy.
| `TILW_SetFlagInstruction` | Sets a given mission flag (true).
| `TILW_ClearFlagInstruction` | Clears a given mission flag (false).
| `TILW_DeleteOpenSlotsInstruction` | Deletes open slots (unslotted playable characters), optionally limited to given factions.
| `TILW_ReactivateEventsInstruction` | Allows given mission events (referenced by name) that have already occured to run another time.
| `TILW_DeactivateEventsInstruction` | Deactivates given mission events (referenced by name), preventing them from running.
| `TILW_EditRespawnTicketsInstruction` | Edit the number of respawn tickets a given faction has, multiple operations are supported.