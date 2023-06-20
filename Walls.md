# Overview
You use a "wall" if you want the place the custom head at a predefined position. As normal HeliumBalloon Walls they are passable, which means you can walk through. They are not part of the map.

Please read the HeliumBalloon Wiki at https://github.com/Kirastur/HeliumBalloon/wiki/walls for a general information about walls.

If you want to use a template containing a custom head, you **MUST** set the behavior to `head`.The behavior defines the movement of a balloon, and custom heads need a different algorithm than falling blocks and entities.

**Limitations:** A custom head can't oscillate. 

All other options are the same as for normal walls.

# Example
    templates:
        demohead:
            head:
                url: "http://textures.minecraft.net/texture/5d86e7bd28c146f71514c782cac055860d1f372b4a9be3fe65cfe1104733ba"

    walls: 
        demowallcustomhead:
            behavior: head
            template: demohead
            x: -171
            y: 99
            z: 339

**Important:**

1. You cannot mix custom heads and "classic" elements in a single template
1. Templates are local to a section. So the Template and the Wall must be declared in the same section.
1. In "Walls", the template is set with "template", while pets are using "templates" as keyword.
1. The Behavior must be set to "head".
1. Custom Heads can't oscillate (e.g. swing up and down)
1. All other options for Walls are valid.
