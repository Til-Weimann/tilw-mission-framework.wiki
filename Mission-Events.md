# The concept

A **mission event** is an event that can occur during a mission based on some conditions.
It can represent almost anything, for example victory for a faction or the spawning of a QRF.

Mission events, created in the properties of the framework entity, have the following attributes:
- **Event name:** Optional name of the event, this could e. g. be "US Victory" or "Spawn QRF".
- **Event instructions:** An events instructions define what happens when the event runs. For example ending the game, displaying a message or spawning AI.
- **Event condition:** The condition term defines under what circumstances the event will occur.


# Event Instructions

When the condition of a **mission event** is met, its instructions are executed after a set delay.
These are many types of instructions, as mentioned below:

## Instruction List

- **TILW_BaseInstruction:** Base class for other instructions, providing the shared delay parameter - not useful for MM.
- **TILW_EndGameInstruction:**
- **TILW_EndGameInstruction:**
- **TILW_EndGameInstruction:**
