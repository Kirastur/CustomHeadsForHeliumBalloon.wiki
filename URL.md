The bitmap pattern for a custom head is loaded from a special microsoft server. So all URLs must start with **`https://textures.minecraft.net/texture`**. This is a limitation of the minecraft client and not of the plugin. So we have no chance to change it.

The most custom head libraries gives you the URL when you click the icon. For example: Our rubik's cube demo was taken from the _minecraft-heads.com_ library:

https://minecraft-heads.com/custom-heads/decoration/754-scrambled-rubik-s-cube

Open this URL ans scroll down to the last option "_Other / Minecraft-URL_":

`http://textures.minecraft.net/texture/5d86e7bd28c146f71514c782cac055860d1f372b4a9be3fe65cfe1104733ba`

Sometimes the library offers you only a large String, e.g. as taken from the line "_Other / Value_" there:

`eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNWQ4NmU3YmQyOGMxNDZmNzE1MTRjNzgyY2FjMDU1ODYwZDFmMzcyYjRhOWJlM2ZlNjVjZmUxMTA0NzMzYmEifX19`

This is the same URL, but Base64 encoded. You need an Online decoder like https://www.base64decode.org/

Enter your large String in the input box there and press "DECODE". Copy the URL from the output box and place it into your _config.yml_.

`{"textures":{"SKIN":{"url":`**`"http://textures.minecraft.net/texture/5d86e7bd28c146f71514c782cac055860d1f372b4a9be3fe65cfe1104733ba"`**`}}}`




