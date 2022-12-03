# Movement

Cat Among Birds uses movement methods that are native to the Godot engine.

Most movement code is based on HeartBeasts tutorial as of the time of writing.
 
## KineticBody2D
Both the player and and the enemies (birds) extend the KineticBody2D node.
### Move and slide
The player scene moves upon its parent scene by using the native `move_and_slide()` function.

Movement gets executed by this function:

![image](https://user-images.githubusercontent.com/66065017/205462000-7d4cc0e6-d808-45fb-a7ca-cb4fc1b88d11.png)

