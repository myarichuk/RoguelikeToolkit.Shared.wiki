# Event-Driven Transitions

The two packages compose well: game systems publish domain events to the
[[EventAggregator]], and small handlers translate those events into state
machine triggers. Producers never know the machine exists, and the machine
never knows who produced the event.

Full example — a locked door that opens when the player arrives carrying
the key (verified against the actual APIs):

```csharp
using RoguelikeToolkit.EventAggregator;
using RoguelikeToolkit.StateMachine;

var events = new EventAggregator();
var door = new StateMachine<DoorState, DoorTrigger, GameContext>(
    DoorState.Closed, new GameContext());

door.Configure(DoorState.Closed)
    .Permit(DoorTrigger.Open, DoorState.Open, ctx => ctx.HasKey);
door.Configure(DoorState.Open)
    .OnEntry(_ => Console.WriteLine("The door creaks open."))
    .Permit(DoorTrigger.Close, DoorState.Closed);

// The key pickup just mutates shared context — no machine knowledge.
_ = events.Subscribe<KeyPickedUp>(_ => door.Context.HasKey = true);

// Arrival becomes a trigger attempt. CanFire keeps the guard failure a
// normal branch instead of an exception.
_ = events.Subscribe<PlayerArrived>(e =>
{
    if (door.CanFire(DoorTrigger.Open))
    {
        door.Fire(DoorTrigger.Open);
    }
    else
    {
        Console.WriteLine($"{e.Door} is locked. Find the key.");
    }
});

events.Publish(new PlayerArrived("north door")); // locked, guard blocks
events.Publish(new KeyPickedUp());               // context flips
events.Publish(new PlayerArrived("north door")); // opens

enum DoorState { Closed, Open }
enum DoorTrigger { Open, Close }

sealed class GameContext
{
    public bool HasKey { get; set; }
}

sealed record PlayerArrived(string Door);
sealed record KeyPickedUp;
```

Output:

```text
north door is locked. Find the key.
The door creaks open.
```

Two things worth noticing:

- `OnEntry` belongs to the state being *entered* — registering it on
  `Configure(DoorState.Open)` is what makes the message print on opening.
- `Fire` throws when the guard blocks, so the `CanFire` check is the
  intended way to probe before committing.
