# Bot support and Practice mode

_Darkest Hour: Europe '44-'45_ has a Practice mode where you can load maps locally and spawn bots. However, official maps normally don't include "pathing" required for bots to navigate, and the bots are very limited in their capabilities. They're **not suited for proper single-player experience**, and only good for target practice and testing/debugging.

# Spawning bots
In Practice mode, open console (<kbd>`</kbd> by default), and type these commands in order:
1. `addbots <amount>`.
2. `debugspawnbots <team index> <amount>`.

Where:
* `<amount>` is the number of bots you want to add;
* `<team index>` is the team for which you want to spawn the bots (`0` — Axis, `1` — Allies).

### Example
Running these commands will spawn 32 bots for each team:
```
addbots 64
debugspawnbots 0 32
debugspawnbots 1 32
```

# Future of single-player with bots
We're not interested in expanding and supporting single-player aspect of the game in any foreseeable future. This requires time and resources that are better spent elsewhere.