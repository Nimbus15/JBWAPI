# Marine Attack Bot — Snapshot

Basic Terran bot that trains marines and attacks the enemy base once 10 are ready.

## Full Code

```java
import bwapi.*;
import java.util.ArrayList;
import java.util.List;

public class MarineAttackBot extends DefaultBWListener {

    private final BWClient bwClient = new BWClient(this);
    private Game game;
    private Player self;
    private boolean attacking = false;

    @Override
    public void onStart() {
        game = bwClient.getGame();
        self = game.self();
        game.setLocalSpeed(20); // slow enough to watch; set 0 for max speed
    }

    @Override
    public void onFrame() {
        List<Unit> marines = new ArrayList<>();
        List<Unit> barracks = new ArrayList<>();
        Unit commandCenter = null;

        for (Unit u : self.getUnits()) {
            if (u.getType() == UnitType.Terran_Marine)          marines.add(u);
            if (u.getType() == UnitType.Terran_Barracks
                    && !u.isBeingConstructed())                  barracks.add(u);
            if (u.getType() == UnitType.Terran_Command_Center)  commandCenter = u;
        }

        // Train SCVs from Command Center
        if (commandCenter != null
                && commandCenter.getTrainingQueue().isEmpty()
                && self.minerals() >= 50) {
            commandCenter.train(UnitType.Terran_SCV);
        }

        // Train marines from every idle Barracks
        for (Unit b : barracks) {
            if (b.getTrainingQueue().isEmpty() && self.minerals() >= 50) {
                b.train(UnitType.Terran_Marine);
            }
        }

        // Once we hit 10 marines, flip the attack flag and never look back
        if (marines.size() >= 10) {
            attacking = true;
        }

        if (attacking) {
            // Find enemy start location as the attack target
            TilePosition enemyStart = game.enemy().getStartLocation();
            Position target = enemyStart.toPosition();

            for (Unit marine : marines) {
                // Only re-issue the attack order if the unit is idle
                if (marine.isIdle()) {
                    marine.attack(target);
                }
            }
        }
    }

    public static void main(String[] args) {
        MarineAttackBot bot = new MarineAttackBot();
        bot.bwClient.startGame(); // blocks until the game ends
    }
}
```

## Wave Variant

Attack in waves of 10 instead of one continuous push:

```java
private int lastAttackWave = 0;

if (marines.size() >= lastAttackWave + 10) {
    lastAttackWave = marines.size();
    Position target = game.enemy().getStartLocation().toPosition();
    for (Unit marine : marines) {
        if (marine.isIdle()) marine.attack(target);
    }
}
```

## Key API Reference

| Call | What it does |
|---|---|
| `bwClient.getGame()` | Gets the current `Game` object — only valid after `onStart()` |
| `self.getUnits()` | All units owned by your player this frame |
| `u.getType() == UnitType.Terran_Marine` | Check unit type |
| `u.isBeingConstructed()` | True while a building is still being built |
| `u.getTrainingQueue().isEmpty()` | True when a production building has nothing queued |
| `commandCenter.train(UnitType.Terran_SCV)` | Queues a unit for production |
| `game.enemy().getStartLocation()` | Returns enemy's starting `TilePosition` |
| `tilePosition.toPosition()` | Converts tile coords → pixel coords (needed for `attack()`) |
| `marine.isIdle()` | True when a unit has no current order |
| `marine.attack(position)` | Orders the marine to move-attack toward a pixel position |

## Next Steps

- Add Barracks construction via `worker.build(UnitType.Terran_Barracks, buildTile)`
- Add Supply Depot logic to avoid supply cap
- See `src/test/java/marinehell/MarineHell.java` for a full production example including `getBuildTile()`
