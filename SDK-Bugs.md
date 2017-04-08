The Red Orchestra SDK is a buggy piece of garbage that's prone to crashing frequently if you don't know what kinds of things to avoid. This page is for enumerating all the ways the SDK fails us every day.

# Things that will crash the editor

* Undoing (`Ctrl`+`Z`) any action that involves a `Projector` actor.