# What is a mission event?

A **mission event** is an event that can occur during a mission based on some conditions.
It can represent almost anything, for example victory for a faction or the spawning of a QRF.

Mission events, created in the properties of the framework entity, have the following attributes:
- **Event name:** Optional name of the event, this could e. g. be "US Victory" or "Spawn QRF".
- **Event instructions:** A list of event instructions, which define what happens when the event runs - for example, ending the game, displaying a message or spawning AI.
- **Event condition:** The condition term defines under what circumstances the event will occur.


# Event Instructions

When the condition of a **mission event** is met, its instructions are executed after a set delay.
There are many types of instructions:

## Instruction List

| Instruction | Description |
| --- | --- |
| `TILW_BaseInstruction` | Base class for other instructions, providing the shared delay parameter - not useful for MM.
| `TILW_EndGameInstruction` | Ends the gamemode with a victory/defeat/etc. for the specified faction.
| `TILW_SendMessageInstruction` | Displays a hint message to all players, or optionally only to specified factions.
| `TILW_SpawnPrefabInstruction` | Spawns the given prefab at the location of another entity, referenced by name.
| `TILW_SpawnGroupInstruction` | Based on the SpawnPrefabInstruction, has an additional parameter for adding initial waypoints.
| `TILW_SpawnVehicleInstruction` | Based on the SpawnPrefabInstruction, has additional parameters for spawning vehicle crew.
| `TILW_AssignWaypointsInstruction` | Adds existing waypoints to existing AI groups, both referenced by name. Optionally, clears already assigned waypoints.
| `TILW_DeleteEntitiesInstruction` | Deletes existing entities by name, together with any children in their hierarchy.
| `TILW_SetFlagInstruction` | Sets a given mission flag (true).
| `TILW_ClearFlagInstruction` | Clears a given mission flag (false).
| `TILW_DeleteOpenSlotsInstruction` | Deletes open slots (unslotted playable characters), optionally limited to given factions.
| `TILW_ReactivateEventsInstruction` | Allows given mission events (referenced by name) that have already occured to run another time.
| `TILW_DeactivateEventsInstruction` | Deactivates given mission events (referenced by name), preventing them from running.
| `TILW_EditRespawnTicketsInstruction` | Edit the number of respawn tickets a given faction has, multiple operations are supported.
| `TILW_EditMapItemInstruction` | Edits an existing briefing or map marker entity.
| `TILW_RunScriptInstruction` | Run a custom entity script. Only use this if you have scripting experience and can't achieve your goal using regular 
| `TILW_ServiceVehiclesInstruction` | Repairs, refuels or resupplies vehicles.
| `TILW_RandomFlagInstruction` | Simple Bernoulli experiment that can randomly set a flag or not.
| `TILW_FlagSamplingInstruction` | Randomly picks and sets k out of several given flags.

Detailed explanations of individual parameters can be seen when hovering over them in the Workbench.


# Event Condition

The **event condition** defines under what circumstances the event will run.
It consists of at least one term, but usually multiple nested terms.

For example, you could make the top level term a conjunction (true if all operands are true), and then add multiple literals (mission flags) as operands.
When the literal terms (mission flags) become true, the top level term becomes true, triggering the event.

> [!TIP]
> All terms have an "invert" checkbox, which will invert its result.

## Term List

| Term | Description |
| --- | --- |
| `TILW_BaseTerm` | Base class for other terms, providing a shared "invert" parameter - not useful for MM.
| `TILW_LiteralTerm` | Literals represent mission flags, which can either be clear (false) or previously set (true) by something else like a trigger.
| `TILW_OperatorTerm` | Base class for operation terms, providing a shared "operands" parameter  - not useful for MM.
| `TILW_ConjunctionTerm` | A conjunction is true when all of its operands are true (false when any are not).
| `TILW_DisjunctionTerm` | A disjunction is true when any of its operands are true (false when none are true).
| `TILW_MinjunctionTerm` | A minjunction is true when at least k of its operands are true.
| `TILW_MaxjunctionTerm` | A maxjunction is true when at most k of its operands are true.
| `TILW_MatchjunctionTerm` | A matchjunction is true when exactly k of its operands are true.
| `TILW_EquivalenceTerm` | An equivalence term is true when its operands are either all true or all false.

As usual, hovering over parameters in the Workbench will give you a more detailed explanation.


# Other

- Mission events will only run during the game phase, so not until after the briefing has ended - unless the "Pregame Event" checkbox is ticked.
- Each event can only run once, unless it is later reactived by the mentioned ReactivateEventsInstruction.