# EventAggregator

Synchronous in-process pub/sub. One shared instance usually lives for the
whole game session; systems subscribe to the event types they care about and
publish without knowing who listens.

```csharp
using RoguelikeToolkit.EventAggregator;

var events = new EventAggregator();

sealed record EnemyDied(string Name, int Xp);
sealed record LevelUp(int Level);

// Subscribe returns IDisposable — disposing unsubscribes.
using var _ = events.Subscribe<EnemyDied>(e =>
    Console.WriteLine($"{e.Name} died, +{e.Xp} xp."));

// Only handlers for the exact published type run.
events.Publish(new EnemyDied("goblin", 10));
```

Notes:

- Handlers run synchronously, in subscription order.
- If several handlers throw, every handler still runs and a single
  `AggregateException` collects the failures in order.
- Publishing with no subscribers is a no-op, not an error.
- `Unsubscribe(handler)` removes by reference and returns whether it was
  there; `SubscriberCount<T>()` tells you how many handlers are registered.
- The aggregator is thread-safe, but keep handlers short — they run inline
  on the publisher's thread.
