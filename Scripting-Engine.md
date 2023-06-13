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
| `room.on_enter.{who,script}` | `$TQ_DOER` = `@PLAYER` or (NPC label) | Player enters a room |
| `room.on_exit.{who,script}` | `$TQ_DOER` = `@PLAYER` | Player exits a room |
| `egress.on_enter.{who,script}` | `$TQ_DOER` = `@PLAYER` | Player uses a particular egress |
| `npc.line.on_say.script` | `$TQ_DOER` = `@PLAYER` | A line of dialog is encountered |
| `npc.on_look.script` | `$TQ_DOER` = `@PLAYER` | Player looks at an NPC |
| `detail.on_look.script` | `$TQ_DOER` = `@PLAYER` | Player looks at a detail |
| `egress.on_look.script` | `$TQ_DOER` = `@PLAYER` | Player looks at an egress |
| `item.on_look.script` | `$TQ_DOER` = `@PLAYER` | Player looks at an item |
| `npc.on_talk.script` | `$TQ_DOER` = `@PLAYER` | Player talks to an NPC |
| `detail.on_use.{with,script}` | `$TQ_DOER` = `@PLAYER` | Player uses a detail |
| `item.on_use.{with,script}` | `$TQ_DOER` = `@PLAYER` | Player uses an Item |

All event keys are specified as objects, not as single keys. This allows flexibility and the addition of new arguments, as well as a consistent framework for game creators to use.

For `on_enter` and `on_exit` scripts, they take an object with keys `who` and `script`. `who` is either a tag or a label of an entity, and if left blank defaults to `@PLAYER`. `@NPC` will tag any NPC in the game, or else a custom tag can be given (once tags are implemented in [GHI #70](https://github.com/dekarrin/tunaq/issues/70)). `script` is the tunascript to execute.

The `use`.`with` is a somewhat more complicated event setup. In this case, attempting to use an object that has a `with` (we'll call it "Object A") by itself will result in a standard interpreter error message to the user. Attempting to use it with some other object (Object B) that it has listed in a `with` list (as the only item) will cause that script to be executed. This flows both ways by default; if Object A defines a script when used with Object B, but Object B defines no use scripts, then trying to use Object B WITH Object A will *also* execute Object A's script. Note however that if Object A defines a use with Object B, but Object B defines a use with Object A, then it DOES matter which one is used WITH the other; using Object A with B will invoke object A's script, using Object B with A will invoke object B's script. Order doesn't matter in those lists.
