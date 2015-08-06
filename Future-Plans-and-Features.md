### TODO
* Basic actions needs a help command
  * By default should give general help (ie, "move" is an action you can maybe use)
  * Should be overridable on both a game-wide and frame-wide basis
* Make "open/close" (as found in "The Mansion") a basic command
  * Should store its own set of state variables, saving users from having to set frame variables for every door
  * Perhaps a new frame property "Openables", which lists things in the scene that can have either an "open" or "close" state.
  * In addition to items being able to catch "use" commands, frames should as well.  This way a dev has the option of catching the use command in the frame it's significant (which may help readability).  If both item and room have a use property, both functions should be called.
### DONE