_Darkest Hour: Europe '44-'45_ has a **limited support for bots**. Majority of maps don't have "pathing" required for bots to navigate, and the bots are quite dumb. However, you can still use them for target practice and testing/debugging. 

To spawn bots in "Practice" mode, open console (<kbd>`</kbd> by default), and type these commands in order:
1. `addbots <amount>`.
2. `debugspawnbots <team index> <amount>`.

Where:
* `<amount>` is a number of bots you want to add;
* `<team index>` is a team for which you want to spawn the bots (`0` — Axis, `1` — Allies).

### Example
Running these commands will spawn 32 bots for each team:
```
addbots 64
debugspawnbots 0 32
debugspawnbots 1 32
```