# StateMachine

A small FSM: states, triggers, one shared mutable context, guards, and
entry/exit actions. Enums work well for states and triggers.

```csharp
using RoguelikeToolkit.StateMachine;

enum Turn { Player, Enemy }
enum Signal { EndTurn }

var sm = new StateMachine<Turn, Signal>(Turn.Player);
sm.Configure(Turn.Player, Signal.EndTurn, Turn.Enemy);
sm.Configure(Turn.Enemy, Signal.EndTurn, Turn.Player);

sm.Fire(Signal.EndTurn); // Turn.Enemy
```

The three-type machine adds a context object shared by every guard and
action — good for things like inventory, HP, or flags:

```csharp
enum DoorState { Closed, Open }
enum DoorTrigger { Open, Close }

sealed class GameContext
{
    public bool HasKey { get; set; }
}

var door = new StateMachine<DoorState, DoorTrigger, GameContext>(
    DoorState.Closed, new GameContext());

door.Configure(DoorState.Closed)
    .Permit(DoorTrigger.Open, DoorState.Open, ctx => ctx.HasKey); // guard
door.Configure(DoorState.Open)
    .OnEntry(_ => Console.WriteLine("The door creaks open."))
    .Permit(DoorTrigger.Close, DoorState.Closed);
```

Notes:

- `CanFire(trigger)` checks permit + guard without firing; `Fire` throws
  `InvalidOperationException` when the trigger is not permitted or the guard
  blocks it.
- `Ignore(state, trigger)` makes firing a no-op instead of an exception —
  handy for inputs that are simply meaningless in some states.
- Guards and actions run under the machine's lock: keep them short and never
  call `Fire` from inside one (re-entry throws).
- `Sequence` counts committed transitions. Pass an
  `IStateTransitionSink` to observe every transition (logging, achievements).
