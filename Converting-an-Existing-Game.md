This page will cover converting existing games made in Godot to work within GCT.

GCT has been written to require as little interaction with the GCT infrastructure as possible. This means games not originally made for GCT should be convertible to work with GCT. If you're planning to convert one of your games to work on GCT, keep in mind a few things:
- The game must be made with GDScript. It is possible to get the project to work on C#, but we want to make the game available for web export. That is not currently possible on C#. Cross-language scripting is also a pain.
- The game should be made with Godot 4.0 at least.
- Since the game will be available for web export, the asset files must be kept relatively small.

# Time Estimate
The time it will take to convert a game will on the complexity of the game. More complicated games will take longer to convert and will have more places for things to go wrong. Simpler games should only take a few hours, depending on your familiarity with the process and a few technical skills.

# Process

The first thing you **MUST** do is make sure you have a backup of the game you intend to convert. Save it on GitHub or save it to a zip, do whatever you feel comfortable with. Just make sure that you can make mistakes and still have access to your original game. 

## Files
Create a folder in res://minigames for your minigame. Move all of your assets and scripts into that folder. Don't add these files:
- project.godot
- .git
- .gitignore
- .godot
- Basically any folder that is just .something, those are usually IDE files.
Unless you are adding assets to res://common, you can usually just copy the entire folder from your Godot project into the minigame folder you've created in res://minigames. Just make sure to take out the files listed above, especially project.godot.

This will immediately break most, if not all, of your resource links. You can fix this in the Godot editor by manually relinking all of the resources. If you have a tool that can search and replace with regex (Notepad++ or any reasonably competent IDE should be able to do this), this can be sped up dramatically.

If you can search and replace with regex, search for the following **in your minigame files**:
```
res:\/\/(?!minigames\/[minigame_name])
```
and replace with the following:
```
res://minigames/[minigame_name]/
```
Make sure to replace `[minigame_name]` with the name of your minigame folder. For example, if you're making chess, the above should look like:
```
res:\/\/(?!minigames\/chess)
res://minigames/chess/
```
Again, make sure you are only replacing these in **your minigame files**. The way this works is it detects any place that references a file and adds minigames/[minigame_name] in front of the file path. **Do not perform search and replace on all files in the project**.

You may also want to limit it to *.tres, *.tscn, and *.gd files.

## Input Map
If your input actions overlap with existing ones, use the existing ones. The movement inputs, for example, are all added already. If you need an action that isn't available in the input map, add it. Just make sure to prepend your game's name to prevent name overlap. For example, if you have a chess game where one of the actions is to flip the table, the action should be named `chess_flip_table` and not just `flip_table`.

## Autoloads
Try to avoid using autoloads wherever possible, but if you need one, make sure to prepend the name of your game to the name. This is for the same reason as the input map: to avoid name conflicts. For example, if you have a chess game and an autoload that is named `ScoreTracker`, change the name to `ChessScoreTracker`.

## Script Changes
Because of the structure of the collage scene, some Godot statements can produce unexpected results. Most of these differences occur in the SceneTree, usually accessed by calling `get_tree()`. This page will just focus on what needs to be replaced. If you'd like to see the details as to _why_, see [Scripting for GCT](https://github.com/GameCreationClubOSU/GCT2025/wiki/Scripting-for-GCT#roots).

In general, perform these replacements:

Game root
```gdscript
var game_root = get_tree().root # From this
var game_root = Coordinator.get_root(self) # To this
```
Scene root
```gdscript
var scene_root = get_tree().current_scene # From this
var scene_root = Coordinator.get_root(self) # To this
```
Change scene with file path
```gdscript
get_tree().change_scene_to_file("res://new_scene.tscn") # From this
Coordinator.change_scene_to_file(self, "res://new_scene.tscn") # To this
```
Change scene with PackedScene
```gdscript
get_tree().change_scene_to_packed(packed_scene) # From this
Coordinator.change_scene_to_packed(self, packed_scene) # To this
```
Mouse mode
```gdscript
Input.mouse_mode = Input.MOUSE_MODE_CAPTURED # From this
Coordinator.change_mouse_mode(self, Input.MOUSE_MODE_CAPTURED) # To this
```