The scripting engine consists of a few components:

* The TunaScript language, used for mutating and checking world state. This is a relatively simple language meant for power-user to expert-user audience and those who enjoy hacking at their games's code. It supports several C-ish syntax structures, including typical operators and function calls. It does *not* have control-flow structures for simplicity sake; control flow and condition checking is done via special keys in the world format and via templating flow control. All identifiers must start with `$`, including functions and variables (called 'flags' in TunaQuest parlance). Strings can be given with or without quotes; without will require escaping text that would signify the start of a new symbol. It has built-in functions, but no new functions may be defined by the end-user.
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

| GHI | TQW Key |  Flags | Executed when |
| --- | ------- | ------ | ------------- |
| [#75](https://github.com/dekarrin/tunaq/issues/75) | `room.on_enter.{who,if,script}` | `$TQ_DOER` = `@PLAYER` or (NPC label) | Player or NPC enters a room |
| [#76](https://github.com/dekarrin/tunaq/issues/76) | `room.on_exit.{who,if,script}` | `$TQ_DOER` = `@PLAYER` or (NPC label) | Player or NPC exits a room |
| [#77](https://github.com/dekarrin/tunaq/issues/77) | `egress.on_enter.{who,if,script,abort}` | `$TQ_DOER` = `@PLAYER` | Player or NPC enters a particular egress (before travel msg) |
| [#78](https://github.com/dekarrin/tunaq/issues/78) | `egress.on_exit.{who,if,script,abort}` | `$TQ_DOER` = `@PLAYER` | Player or NPC enters a particular egress (after travel msg) |
| [#27](https://github.com/dekarrin/tunaq/issues/27) | `npc.line.on_say.{if,script}` | `$TQ_DOER` = `@PLAYER` | A line of dialog is encountered |
| [#80](https://github.com/dekarrin/tunaq/issues/80) | `npc.on_look.{if,script}` | `$TQ_DOER` = `@PLAYER` | Player looks at an NPC |
| [#29](https://github.com/dekarrin/tunaq/issues/29) | `detail.on_look.{if,script}` | `$TQ_DOER` = `@PLAYER` | Player looks at a detail |
| [#62](https://github.com/dekarrin/tunaq/issues/62) | `detail.on_use.{with,if,script}` | `$TQ_DOER` = `@PLAYER` | Player uses a detail |
| [#81](https://github.com/dekarrin/tunaq/issues/81) | `egress.on_look.{if,script}` | `$TQ_DOER` = `@PLAYER` | Player looks at an egress |
| [#82](https://github.com/dekarrin/tunaq/issues/82) | `item.on_look.{if,script}` | `$TQ_DOER` = `@PLAYER` | Player looks at an item |
| [#79](https://github.com/dekarrin/tunaq/issues/79) | `npc.on_talk.{if,script}` | `$TQ_DOER` = `@PLAYER` | Player talks to an NPC |
| [#61](https://github.com/dekarrin/tunaq/issues/61) | `item.on_use.{with,if,script}` | `$TQ_DOER` = `@PLAYER` | Player uses an Item |

All event keys are specified as objects, not as single keys. This allows flexibility and the addition of new arguments, as well as a consistent framework for game creators to use. It further allows the use of conditional `if` keys.

The `if` key allows conditionals to be given in tunascript. The event will only occur when both the thing happens, *and* the if ts evaluates as true.

For `egress.on_enter` and `egress.on_exit`, if `abort` is set to true the egress traversal will not occur. The player/npc will not be moved to the new location. If an egress is aborted within `on_enter`, the travel message is not displayed. If an egress is aborted within `on_exit`, the travel message *is* displayed.

For `on_enter` and `on_exit` scripts, they take an object with keys `who` and `script`. `who` is either a tag or a label of an entity, and if left blank defaults to `@PLAYER`. `@NPC` will tag any NPC in the game, or else a custom tag can be given (once tags are implemented in [GHI #70](https://github.com/dekarrin/tunaq/issues/70)). `script` is the tunascript to execute.

The `use`.`with` is a somewhat more complicated event setup. In this case, attempting to use an object that has a `with` (we'll call it "Object A") by itself will result in a standard interpreter error message to the user. Attempting to use it with some other object (Object B) that it has listed in a `with` list (as the only item) will cause that script to be executed. This flows both ways by default; if Object A defines a script when used with Object B, but Object B defines no use scripts, then trying to use Object B WITH Object A will *also* execute Object A's script. Note however that if Object A defines a use with Object B, but Object B defines a use with Object A, then it DOES matter which one is used WITH the other; using Object A with B will invoke object A's script, using Object B with A will invoke object B's script. Order doesn't matter in those lists.
