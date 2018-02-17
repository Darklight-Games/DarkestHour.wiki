# Administrative
## `AdminLogin <Password:String>`
Logs in as administrator.

## `AdminLoginSilent <Password:String>`
Logs in as administrator silently.

## `AdminLogout`
Logs out as administrator.

## `Admin <Command:String...>`
Runs a command as the administrator. This is required for running server-side commands from the client (eg. `ResetGame` etc.).

## `ResetGame`
Starts a 10 second countdown, then resets the round.

`AddBots <Num:Integer>`
`resetgame`

# Debugging
## `Stat <All|Audio|FPS|Game|Hardware|Net|None|Render>`
## `RMode <Mode:Integer[0..7]>`
## `Slomo <T:Float>`
Sets the time dilation of the game logic, where a `T` of `1.0` is normal speed, `2.0` is twice normal speed, `0.5` is half normal speed etc.
