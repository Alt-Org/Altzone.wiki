# Battle scene guide

*Currently under the scene name "74-Battle-Game"*

This is the main scene to be used as the arena for the actual build of the game.


## Prefabs

### Prefab GameplayArea

### Prefab ArenaStatus

The prefab contains 2 UI elements that will transition on and off to show which side is a "Frozen" state, when the ball has reached that side.
(When the ball enters the Red side, the frozen graphic will show. When the ball leaves, then the graphic will turn off).

The **Frozen** var in the inspector is for the graphic that will be used to show something instead of a simple white color.

The "Red Area" and "Blue Area" Under the **TeamAreas** are for the images and what space they'll occupy on the screen (It should 50/50)

**Duration** is for the amount of time it takes for the image to fade in and out


### Prefab SlingshotUI

### Prefab FmodBackgroundMusic

