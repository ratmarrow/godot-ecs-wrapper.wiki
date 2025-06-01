Written here is simple tutorial on how to make something using the Godot ECS Wrapper.

# Setting up your project

The Godot ECS Wrapper is very simple to get up and running.

First, you need to clone the repository into your project directory. Alternatively, you can download and unzip the files into your directory.

```
git clone https://github.com/ratmarrow/godot-ecs-wrapper.git
```

There will be errors when the scripts get imported, this is because you have to set up the three core autoloads.

Go to `Project > Project Settings > Globals` to add the Entities, Components, and Systems scripts as autoloads. `monitor.gd` is optional.

These can be found in `godot-ecs-wrapper/scripts/base/autoload/`

![image](https://github.com/user-attachments/assets/3f419305-87c9-4f1e-b745-fe150483f3ab)

You are now ready to start making game logic.
