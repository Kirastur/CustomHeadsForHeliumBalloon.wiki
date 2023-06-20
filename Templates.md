Currently you cannot combine a custom head with other Elements like blocks or animals. This is because the Custom Head has a different movement which is not synchron with other entities or falling blocks. So a HeliumBalloon Template can only contain one single custom head.

# Parameters in the section "templates.(TemplateName).head"
### url
_Mandantory_

Define the URL where the image for the custom head should be taken from. Please read [[URL]] how to get an URL and which format the URL must have.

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
The following template defines a rubics cube taken from 
