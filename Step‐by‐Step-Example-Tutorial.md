Written here is a step-by-step tutorial on how to make something using the Godot ECS Wrapper. It's gonna be wordy, but that's so no child is left behind in the perils of my code.

# Setting up your project

The Godot ECS Wrapper is very simple to get up and running.

## Clone the repository

First, you need to clone the repository into your project directory. Alternatively, you can download and unzip the files into your directory.

```
git clone https://github.com/ratmarrow/godot-ecs-wrapper.git
```

There may be errors when the scripts initially get imported, this is because you have to set up the three core autoloads.

## Creating the autoloads

Go to `Project > Project Settings > Globals` to add the Entities, Components, and Systems scripts as autoloads. `monitor.gd` is optional, but provides quick and dirty information on resources used and the state of the ECS wrapper.

These can be found in `godot-ecs-wrapper/scripts/base/autoload/`

![image](https://github.com/user-attachments/assets/3f419305-87c9-4f1e-b745-fe150483f3ab)

## Create component directory

Next, you want to create a directory where your component scene resources will be stored. ***This is necessary so the Components autoload can preload the component.***

The Components autoload automatically looks inside `res://godot-ecs-wrapper/node_trees/components` for scene resources. So if you don't want to change the path string, create that directory. 

We are now ready to start writing game logic.

# Creating a game

For this tutorial, we are going to throw together a very rudimentary top-down character.

## Creating the components

Component creation is as simple as making a script and/or a scene resource. For this example, we are going to make three component:
- One that uses a custom script.
- One that uses a built-in Godot type.
- One that is meant to be a child of a component.

### Input Receiver Component

We will start with the Input Receiver component. This will be in charge of telling the world that our entity wants to receive player input, as well as storing the received input values.

Create a new script inheriting `Node`, call it `input_receiver_component.gd`, and give it the class name `InputReceiverComponent`.

![image](https://github.com/user-attachments/assets/0d6ed213-3312-4322-b5ee-c20969d168be)

You also want to define a Vector2 called `direction`. When all is said and done you should have this:

```GDScript
class_name InputReceiverComponent extends Node

var direction : Vector2
```

Next, we need to make a scene resource of this script. We will do this by creating a new scene of our new `InputReceiverComponent` type in our components directory. I have called it `input-receiver.tscn` because I want the name of the component in code to be `input-receiver`.

![image](https://github.com/user-attachments/assets/2635430e-332c-49aa-8c4f-cc4fa0ca5480)

### Character Body Component

Now that we have input, we are going to need a `CharacterBody2D` to control. For this example, we won't need to make a new script for the component, we will just need to make a scene for it.

In your component directory, create a new scene of type `CharacterBody2D`. I have called it "character-body.tscn".

The newly created scene will throw a warning because it doesn't have a collision shape. You can either make it a component, or you can make it part of the `character-body.tscn` tree. For this example, we will do the latter. Add a `CollisionShape2D` as a child of the `character-body` node, and give it a `CircleShape2D` with a radius of 64 pixels.

![image](https://github.com/user-attachments/assets/55e69bd9-1a36-4bd2-9a58-8f160efa1c24)

### Sprite Component

Finally, create a new scene of type `Sprite2D` in your component directory. This will be our child component. I have called mine "sprite.tscn" and made the sprite the default `icon.svg` picture, because it's funny.

![image](https://github.com/user-attachments/assets/b21f43b4-2fe7-4ff8-bda1-e68f0242accf)

We are now able to start making systems.

## Writing our systems

For this tutorial, we will be making three systems:
- One for gathering input and relaying it to `InputReceiverComponents`

- One for moving our character.

- One for spawning characters.

When creating systems, you can either make them of type `Node`, or type `System`. The `System` type comes with an empty, annotated template for systems, and can allow you to write logic that runs on all your systems if you so choose. Figured it would be nice to have. 

This tutorial will make systems inherit from the `System` type.

> If you intend to use the `System` node type in system creation, you can drag out the `script_templates` directory from the cloned repository into `res://` so that Godot can recognize the template.

### Input System

We will start by creating a new script called `input_system.gd` of type `System`, and we will give it the class name `InputSystem`. 

> If you used the System Framework template, you would see a large comment block on the top of the script. I have taken the liberty to exclude them in this tutorial.

You will then create a new archetype containing the `input-receiver` component.

```GDScript
class_name InputSystem extends System

# I heavily encourage you to change the names of your archetype definitions to be more specific.
# Components are represented as `StringName`, so you can compare using an identical `String`.
var receivers := Archetype.new(["input-receiver"])
```

From here, we will establish our input gathering loop. We will start with creating a simple input vector from Godot's built-in keybindings.

```GDScript
func _physics_process(_delta: float) -> void:
	# We will collect the input outside of the entity loop
	# so we don't recalculate it for every single input receiver in world.
	var input := Input.get_vector("ui_left", "ui_right", "ui_down", "ui_up")
``` 

And after this, we will make our loop.

```
func _physics_process(_delta: float) -> void:
	# We will collect the input outside of the entity loop
	# so we don't recalculate it for every single input receiver in world.
	var input := Input.get_vector("ui_left", "ui_right", "ui_down", "ui_up")
	
	for ent in receivers.get_entities():
		# You don't HAVE to cast the type explicitly, I just prefer it for code completion.
		var c_receiver = Entities.get_components(ent)["input-receiver"] as InputReceiverComponent
		
		c_receiver.direction = input
```

### Character Motion System

Create a system as you have previously, and call this one `CharacterMotionSystem`.

Define an archetype that looks for the previously created `input-receiver` and `character-body` components.

### Character Spawning System