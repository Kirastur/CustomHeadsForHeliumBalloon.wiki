Currently you cannot combine a custom head with other Elements like blocks or animals. This is because the Custom Head has a different movement which is not synchron with other entities or falling blocks. So a HeliumBalloon Template can only contain one single custom head.

# Parameters in the section "templates.(TemplateName).head"
### url
_Mandantory_

Define the URL where the image for the custom head should be taken from. Please read the [[URL]] chapter how to get an URL and which format the URL must have.

### x, y and z
_Default:_

    x: 0.0
    y: 0.0
    z: 0.0

Every template has a central position. This central position is defined by the rule (_distanceFromPlayer_ and _angleFromPlayerDirection_). But the custom head can be positioned a bit outside the central position by defining the difference coordinates here.

### custom
_Default: empty_

A string usable for 3rd party extensions. Pleas see the HeliumBalloon API for more information.

# Example
The following template defines a rubik's cube taken from https://minecraft-heads.com/custom-heads/decoration/754-scrambled-rubik-s-cube

    templates:
        demohead:
            head:
               url: "http://textures.minecraft.net/texture/5d86e7bd28c146f71514c782cac055860d1f372b4a9be3fe65cfe1104733ba"

**Important:** Templates are only local to the config section they are defined in. If you define a template in the HeliumBalloon _config.yml_ you cannot use this template for a pet defined in CustomHeadsForHeliumBalloon _config.yml_.

