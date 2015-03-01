Space Bar uses the Sharecart1000 save file in the following way:

## MapX and MapY
Simply writes the worldX and worldY values of the Player object. It does not use the values previously contained there.

## Miscs
* 0: score
* 1: hiscore
* 2: determines number of lives if Switch0 = TRUE, otherwise not used
* 3: determines number of bombs (modded with max number of bombs, which is 3)

## PlayerName
Loads it into the Name field when it's a game over. Saves over the name with the new name typed in.

## Switches
Randomly changes the switch values when a player name is entered in Version 1.*.

### Future Use of Switches and What They Stand For
Except for switches 0-2 and 7, any switch turned true has an equal chance of activating since the other switches are different game modes for Space Bar.

* 0: Turns on/off a variable number of lives.
* 1: Turns on/off window screen movement (not screen shake, though, that's a feature).
* 2: Switches between astronaut/ship player image.
* 3: Vertical Space Bar Mode
    * Space Bar, but vertically-presented rather than horizontally. Everyone shoots either up or down, and moves up or down.
* 4: Space Box Mode
    * No movement. Player can only shoot in 8 directions using the numkey pad (or around the sd keys) while non-shooting enemies fly towards the player. Window is shaped like a box.
* 5: Space Jar Mode
    * Movement is on a donut path going only left or right, with enemies coming out from the center of the screen. They shoot towards the player. Window is shaped like a box.
* 6: Space Seek Mode
    * The screen is a small bar horizontally around the player in the center. Movement actually moves the window screen. The player has to move around to find enemies. I might add a map in if it gets too difficult. Enemies move and shoot, not necessarily towards the player.
* 7: Space Boss Mode
    * Bosses keep coming. No randomly-generated enemies. If the switch is set to TRUE, has a 75% chance of activating for the selected game mode.
* All switches set to TRUE: Space ??? Mode is a possible game mode to be activated.
    * ...I have no clue what Space ??? is, either! ...Maybe a fullscreen version of Space Bar.