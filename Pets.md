# Overview
You use a "pet" if you want the custom heat to follow a player. Please read the HeliumBalloon Wiki at https://github.com/Kirastur/HeliumBalloon/wiki/pets for a general information about pets.

If you want to use a template containing a custom head, you **MUST** set the behavior to `head`.The behavior defines the movement of a balloon, and custom heads need a different algorithm than falling blocks and entities.

**Limitations:** A custom head can't oscillate. 

All other options are the same as for normal pets.

# Example
    templates:
        demohead:
            head:
                url: "http://textures.minecraft.net/texture/5d86e7bd28c146f71514c782cac055860d1f372b4a9be3fe65cfe1104733ba"

    pets:
        demohead:
            behavior: head
            templates: demohead

**Important:**

1. You cannot mix custom heads and "classic" elements in a single template
1. Templates are local to a section. So the Template and the Pet must be declared in the same section.
1. The Behavior must be set to "head".
1. Custom Heads can't oscillate (e.g. swing up and down)
1. All other options for Pets are valid (icon, description) and they participiate in GUI like other pets.


