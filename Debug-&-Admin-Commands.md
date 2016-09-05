This list of debug commands is not consolidated.

# Game Debug

***

**DebugSetRoleLimit** `(int Team, int Index, int NewLimit)`
> Quick test function to change a role's limit (Allied only)
> function doesn't support bots

***

**SetAlliesToAxisRatio** `(float Value)`
> Function for changing the AlliesToAxisRatio for testing and real time balance changes

***

**SetHardTeamRatio** `(bool bNewHardTeamRatio)`
> Function for changing bHardTeamRatio at real time

***

**SetReinforcementInterval** `(int Team, int Amount)`
> Function for changing a team's ReinforcementInterval

***

**WinRound** `(optional int TeamToWin)`
> Function for winning a round

***

**SetReinforcements** `(int Team, int Amount)`

***

**CaptureObj** `(int Team)`
> Function to allow for capturing a currently active objective (for the supplied team), useful for debugging

***

**ChangeRoundTime** `(int Minutes, optional string Type)`
> This function is for admins who want to change round time on the fly, can pass a value (in minutes) and a type (default is to set)

***

**SwapTeams**
> This function will initiate a reset game with swap teams

***

**MidGameVote**

***

# Player Debug

***

**BehindView** `(bool B)`

***

**DebugLockWeapons** `(int Seconds)`

***

**FOV** `(float F)`

***

**DoLog** `(string LogMessage)`
> New debug exec for an easy way to write to log in-game, on both server & client in multi-player

***

**DebugObstacles** `(optional int Option)`
> * 0: Make all obstacles intact
* 1: Clear all obstacles
* 2: Randomly make all obstacles intact or cleared (50/50 chance)
* 3: Print out the amount number of obstacles
* 4: Reset obstacles as though a new round has started

***
