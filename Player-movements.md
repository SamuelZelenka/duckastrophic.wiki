## LEFT AND RIGHT MOVEMENT ##
# About
The left and right movement is the default movements available for the player when you start the game. Through pressing on the button associated with the sprites of either a left or right arrow, the player will move in the same direction as the arrow.

# FYI
* The left and right movements are the default buttons on the player's actionbar and can be switched out, like any other action. If you switch out the right movementbutton for jump, the player will no longer be able to move to the right.
* Therefore, you should think ahead when you build your path and switch buttons accordingly throughout the game.

Project paths:
LEFT MOVEMENT Assets/Scripts/Actions/PlayerActions/MoveLeft.cs
RIGHT MOVEMENT Assets/Scripts/Actions/PlayerActions/MoveRight.cs

## JUMP ##
# About
When the right button has been aquired and placed into an action slot, the player can press the assigned key to jump into the air. The player will also jump in a diagonal direction if the jump and a movement button is pressed at the same time.

# FYI
* The player must be on the ground to be able to jump, and therefore cannot jump mid-air during a fall.

Project path: Assets/Scripts/Actions/PlayerActions/Jump.cs

## LEFT AND RIGHT DASH ##
# About
As the left and right movement, there are two buttons with special arrows representing the left and right dash. These buttons can be aquired through picking up a button from the level. While pressing this button, the player will do a diagonal dash up in the air, in the specified direction.

# FYI
* The dash is a direction movement combined with a jump, basically. It's pretty handy. Just saying.

Project path: Assets/Scripts/Actions/PlayerActions/Dash.cs