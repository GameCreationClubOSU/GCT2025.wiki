We've done what we could to make sure that developing a minigame for GCT should be identical to developing a normal Godot. However, there are a few inevitable caveats. This page will attempt to document the caveats which are not directly related to scripting.

# File Structure
**Every** file should be in snake_case. That is to say, lowercase all letters and place an underscore between words. There are some issues regarding case sensitivity with certain operating systems and with Git that we want to avoid entirely. There are no exceptions to this. 

Every minigame should have one folder in the res://minigames folder. All of the files that you add should be in that folder. There are no strict rules for how you should structure your files within your minigame's folder.

You can access files outside your folder, but try not to access files that belong to someone else's minigame. This is to avoid dependency issues. For example, let's say minigame A is accessing a texture from minigame B. If that texture is no longer needed in B, B may delete that texture, leading to a missing texture in A.

If there's some asset or script you think would be useful outside of just one minigame, let the officers know and we can coordinate to move it into res://common.

# Collage
The "collage" is the main scene that contains all the minigames. It serves as the main way that the player will navigate around. Every new minigame will have to be added to the collage scene. You may also add elements on the collage outside of your minigame. Avoid putting things near other people's games.

## Miniframes
This is the name given to the frames that contain the minigames.

To add a minigame to a board, instantiate a miniframe scene on the board. The scene template is located at res://minigames/miniframe/miniframe_template.tscn. Then, set the Scene property in the inspector to the scene of your minigame.

These miniframes will only process the minigame inside is in focus (i.e. if it has been clicked on). The minigame will be paused if it is not in focus for performance reasons. Avoid setting the process mode of any node to ALWAYS if you don't need it. 

# Autoloads
Try to avoid using Autoload nodes whenever you can. This is to avoid multiple people adding Autoloads with the same name. If you need an Autoload, make sure to prepend your minigame's name to it. So for example if you need a Autoload named PointTracker and your minigame is called Tetris, call it TetrisPointTracker to minimize the chances of two people using the same Autoload name.

# Input map
Input maps suffer from the same issues as Autoloads. There are a few actions registered already since they're likely to be very common. If you can use those, do that. If not, you should prepend the name of your game to the action. For example, if you're developing a board game named "Example" and would like a hotkey to roll rice, call the action "example_roll_dice" rather than just "roll_dice." Checking for a keycode directly is also acceptable, though generally considered bad practice.

In addition, make sure to never use the Escape key for anything. That's the key to leave a minigame.
