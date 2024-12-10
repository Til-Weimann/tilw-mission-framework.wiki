# Mission Events

A **mission event** is an event that can occur during a mission based on some conditions.
It can represent almost anything, for example victory for a faction or the spawning of a QRF.

Mission events, created in the properties of the framework entity, have the following attributes:
- **Event name:** Optional name of the event, this could e. g. be "US Victory" or "Spawn QRF".
- **Event instructions:** [Event instructions](https://github.com/Til-Weimann/tilw-mission-framework/wiki/Event-Instructions) define what happens when the event runs. For example, to end the game, display a message or spawn AI.
- **Event condition:** The event condition term defines under what circumstances the event will occur.