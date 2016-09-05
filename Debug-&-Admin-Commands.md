This list of debug commands is not consolidated.

**DebugSetRoleLimit** `(int Team, int Index, int NewLimit)`
> Quick test function to change a role's limit (Allied only)
> function doesn't support bots

// Function for changing the AlliesToAxisRatio for testing and real time balance changes
SetAlliesToAxisRatio(float Value)

// Function for changing bHardTeamRatio at real time
SetHardTeamRatio(bool bNewHardTeamRatio)

// Function for changing a team's ReinforcementInterval
SetReinforcementInterval(int Team, int Amount)

// Function for winning a round
WinRound(optional int TeamToWin)

SetReinforcements(int Team, int Amount)

// Function to allow for capturing a currently active objective (for the supplied team), useful for debugging
CaptureObj(int Team)

// This function is for admins who want to change round time on the fly, can pass a value (in minutes) and a type (default: set)
ChangeRoundTime(int Minutes, optional string Type)

// This function will initiate a reset game with swap teams
SwapTeams()

MidGameVote()