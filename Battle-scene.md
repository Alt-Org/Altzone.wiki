`Huom! Tämä sivu koskee vanhentunutta versiota vuodelta 2022`

# Battle scene guide

*Currently under the scene name "74-Battle-Game"*

This is the main scene to be used as the arena for the actual build of the game.


## Prefabs

### Prefab GameplayArea

### Prefab ArenaStatus

The prefab contains 2 UI elements that will transition on and off to show which side is a "Frozen" state, when the ball has reached that side.
(When the ball enters the Red side, the frozen graphic will show. When the ball leaves, then the graphic will turn off).

The **Frozen** var in the inspector is for the graphic that will be used to show something instead of a simple white color.

The **Red Area** and **Blue Area** Under the ___TeamAreas___ are for the images and what space they'll occupy on the screen (It should 50/50)

**Duration** is for the amount of time it takes for the image to fade in and out


### Prefab SlingshotUI

The SlingshotUI prefab contains 2 separate lines for both teams. The lines only show up when the ball will be instantiated on round start and disappear  after that. These lines use the same system that determines the trajectory of the ball mentioned __[here](https://github.com/Alt-Org/Altzone/wiki/Pallo-ja-sen-liikkuminen)__.

Both teams use the same script (with different values) to project the lines of their teams. The **Team Number** MUST ALWAYS be the same number of said team (eg. Team1 = 1, Team2 = 2).

In ___Line Settings___ there are 2 variables.
**Line Object** is the LineRenderer object that will change according to the teams positioning.
**Line Length Multiplier** Is a value that can be used to change the length of the projected line


### Prefab FmodBackgroundMusic

