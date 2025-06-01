Written here is simple tutorial on how to make something using the Godot ECS Wrapper.

# Setting up your project

The Godot ECS Wrapper is very simple to get up and running.

## Clone the repository

First, you need to clone the repository into your project directory. Alternatively, you can download and unzip the files into your directory.

```
git clone https://github.com/ratmarrow/godot-ecs-wrapper.git
```

There may be errors when the scripts initially get imported, this is because you have to set up the three core autoloads.

## Creating the autoloads

Go to `Project > Project Settings > Globals` to add the Entities, Components, and Systems scripts as autoloads. `monitor.gd` is optional.

These can be found in `godot-ecs-wrapper/scripts/base/autoload/`

![image](https://github.com/user-attachments/assets/3f419305-87c9-4f1e-b745-fe150483f3ab)

## Create component directory

Next, you want to create a directory where your component scene resources will be stored. ***This is necessary so the Components autoload can preload the component.***

The Components autoload automatically looks inside `res://godot-ecs-wrapper/node_trees/components` for scene resources. So if you don't want to change the path string, create that directory. 

You are now ready to start writing game logic.

# Creating a game

For this tutorial, we are going to throw together a very rudimentary top-down character. To do this, we are going to need components.

Component creation is as simple as making a script and a scene resource.