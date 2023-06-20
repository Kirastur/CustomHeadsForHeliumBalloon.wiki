This plugin dosn't implement an API. It is fully integrated into the HeliumBalloon API.

If you want to develope your own Observer to control CustomHead-Elements, your observer must implement the "HeadObserver" interface. This is needed because the Element must be destoyed before Lib's Disguises is unloaded. 

In HeliumBallon API this plugin  registers the following components:
* New Element "head"
* New Behavior "head"
* Register the CustomHeadsForHeliumBalloon _config.yml_ as source for an additional configuration section, so HeliumBalloon loads rules, templates, pets, walls etc. from there.

