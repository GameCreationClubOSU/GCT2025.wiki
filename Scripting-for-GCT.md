Generally, a script that works in a normal Godot game should work here. It shouldn't feel like learning a new engine/language. There are a few caveats to keep in mind.

# Code Style
For code that is specific to a minigame, we will not enforce a style. If you'd like a style guide to follow, use [Godot's GDScript style guide](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html).

# Coordinator
Coordinator is an Autoload node that is always available, even if you're testing a scene independently. It's also designed to work when running without the collage scene, so you can test your games outside of the collage scene.

# SceneTree
If your script needs to access the SceneTree for anything like getting the root node or swapping scenes, there are some caveats.

## Roots
First, some terminology. There is the root node of the entire game. We'll call this the **game root**. There is also the root node of the main scene, let's call this the **scene root**. When in the editor, your main scene typically looks something like this:

![Screenshot 2024-12-30 182656](https://github.com/user-attachments/assets/14da35b1-80ff-4437-b445-4b982af94760)

When the game is run, the scene tree looks like this:

![Screenshot 2024-12-30 183710](https://github.com/user-attachments/assets/1bd9ddf3-ccbe-4d47-8fbc-4b0f3336ecfa)

However, in the collage scene, the scene tree will look this:

![Screenshot 2024-12-30 183914](https://github.com/user-attachments/assets/72b3b28e-dc85-4a92-af99-90cfd6737b0a)

If you wanted to get the root node of your scene, you would normally do something like
```gdscript
var game_root = get_tree().root
var scene_root = get_tree().current_scene
```
However those two lines would get you the global game root and the collage scene root. Most of the time that's not what you want. You want the minigame scene root or the minigame game root. To do that, use one of the following lines:
```gdscript
var game_root = Coordinator.get_root(self)
var scene_root = Coordinator.current_scene(self)
```
Coordinator will retrieve the relevant node for you. It can also detect if it's in the collage scene, so don't worry about checking for that.

## Swapping Scenes
Generally if you wanted to change the main scene (for changing levels, for example), you'd use
```gdscript
get_tree().change_scene_to_file("res://new_scene.tscn")
# Or, if you have the scene as a PackedScene object:
get_tree().change_scene_to_packed(packed_scene)
```
But that would change the collage scene, which is not good. Generally, you just want to change the scene inside the miniframe. You can do that with
```gdscript
Coordinator.change_scene_to_file(self, "res://new_scene.tscn")
# Or:
Coordinator.change_scene_to_packed(self, packed_scene)
```
This can also detect if it's in the collage scene. If it isn't, then it'll just revert to normal Godot behavior.

## Mouse Mode
You may want to lock the mouse cursor. Normally this is just
```gdscript
Input.mouse_mode = Input.MOUSE_MODE_CAPTURED # Or whatever other mode you'd like
```

To prevent this from locking the mouse in the collage scene, use
```gdscript
Coordinator.change_mouse_mode(self, Input.MOUSE_MODE_CAPTURED)
```
instead.