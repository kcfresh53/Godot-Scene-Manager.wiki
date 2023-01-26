# Welcome to the Godot-Scene-Manager wiki!
To further elaborate on how this project works, we first need to look at how to set it up in your existing projects.

1. The scene handler node should be set as your default scene with your main scene set as a child of the "Current Scene" node.

![image](https://user-images.githubusercontent.com/62062589/214965378-03b84865-f3c5-474c-b263-7eaa763dcaf1.png)

2. The SceneManager.gd script should be assigned as an autoload script.

![image](https://user-images.githubusercontent.com/62062589/214965672-dfb241e3-e22f-4ee2-91f6-38f584edf688.png)

3. Before making any scene transitions, you will need these lines in your scripts:

```
# Sets the scene to transition to
export (Resource) var transition_scene = null

# Stores the scene path to go back to
export (String, FILE) var previous_scene_path

# Is updated on_ready to avoid cyclic references
var previous_scene


func _ready():
	# loading previous Scene
	previous_scene = load(previous_scene_path)
```

These lines could be attached to a button used to transition between scenes.
To make sure something happens, attach this to your condition to make the scene change:

```
if transition_scene != null:
	SceneManager.emit_signal("go_to_next_scene", transition_scene, previous_scene)
```
Your condition could be when a button is pressed.

![image](https://user-images.githubusercontent.com/62062589/214968373-2e8e5b70-b374-4270-90df-35dcf8c01c06.png)

4. Now that you can change scenes you will need to go back. In order to do so you need to emit a the "go_to_prev_scene" signal.

`SceneManager.emit_signal("go_to_prev_scene")`

### Happy Coding!