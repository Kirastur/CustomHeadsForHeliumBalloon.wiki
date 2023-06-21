## Introduction
The original HeliumBalloon plugin was created on the premise that only the plain Spigot API should be used. But for Minecraft Custom Heads you must use Java Reflection to modify a hidden data structure in the minecraft block. So we decided to separate the code for custom heads from the regular HeliumBalloon code and put it in a separate plugin, and here it is.

## General Purpose
HeliumBalloon allows you to build a "pet", and let the pet follows the player. A pet can be a set of blocks, a Living Entity (e.g. a cat), or some specials like minecart or armorstands. Now you can construct you pet using custom heads.

## Usage example
Place this plugin and its [[Prerequisits]] into the minecraft server plugin folder and start the server. Log into the server with a player having OP permissions. As player enter the command `/balloon assign demohead`. You will see a rubik's cube as your new pet.

## Next steps
Goto your favorite custom head library and select a head you want. Get the URL for this head (it must start with "https://textures.minecraft.net/texture").
Then edit the config.yml file according to the HeliumBalloon Syntax rules to create your own template and pet. Keep the following limitations in mind:

* In the Template the Element must be named as "head".
* The "head" can contain only one parameter: the "URL".
* Templates containing a custom head cannot contain other elements.
* Templates having a custom head can only be used as "pets" and "walls", not as "rotators".
* In the pets and walls configuration you must set the "behavior" to "head". You cannot use custom heads with the default behavior.

## Example
The following configuration creates a template having a rubics cube as custom head. Then this template is used to create a pet called "demohead".

    templates:
        demohead:
            head:
               url: "http://textures.minecraft.net/texture/5d86e7bd28c146f71514c782cac055860d1f372b4a9be3fe65cfe1104733ba"

    pets:
        demohead:
            behavior: head
            templates: demohead
