The scripting engine consists of a few components:

* The TunaScript language, used for mutating and checking world state.
* The templating language, used for templating descriptions and player-displayed text. This can contain TunaScript clauses, but these clauses may only call "query" functions (pure functions with no side-effects).
* The TunaScript engine, with a series of built-in functions.
* A series of keys on world game objects that attach pieces of script to them, called to determine if they are active. The definition of active changes based on the type of the object, but in general is whether the player can see and interact with it.
* A series of keys on world game objects that attach pieces of script to them, called when certain events occur. This includes looking at something, encountering something, etc.

## Active Script

The key that determines if an object is 'active' is `if`. It is present on the following entities:
* `Item`
* `NPC`
* `Detail`
* `Egress`

Rooms are always active but access to them is restricted by egresses to them.

## Mutation Events

The following events will be able to trigger script executions. "TQW Key" is the key in TQW files where the event script is given. "Flags" is flags that are auto-set by the engine immediately on call of the event (and can therefore be queried to find information on it).

| TQW Key |  Flags | Executed when |
| ------- | ------ | ------------- |
| `room.events.enter` | `$TQ_DOER` | Player enters a room |
| `room.events.exit` | `$TQ_DOER` | Player exits a room |
| `egress.events.enter` | `$TQ_DOER` | Player uses a particular egress |
| `room.events.enter_npc` | `$TQ_DOER` | NPC enters a room |
| `room.events.exit_npc` | `$TQ_DOER` | NPC exits a room |
| `egress.events.enter_npc` | `$TQ_DOER` | NPC uses through a particular egress |
| `npc.line.events.script` | `$TQ_DOER` | Player encounters a line of dialog while talking to NPC |
| `npc.events.look` | `$TQ_DOER` | Player looks at an NPC |
| `detail.events.look` | `$TQ_DOER` | Player looks at a detail |
| `egress.events.look` | `$TQ_DOER` | Player looks at an egress |
| | | Player looking at an item |
| | | Player talking to an NPC |
| | | Player using an Item (WITH, etc keys tbd) |
| | | Player using a detail (WITH, etc, keys tbd) |
