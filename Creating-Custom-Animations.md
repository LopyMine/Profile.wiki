# About Custom Animations

Custom Animation in PatPat mod can be created via vanilla resourcepacks. Basicly, your resourcepack must have two main files, it's:
- Animation Texture
- Animation Settings
- (**Optional**) Animation Sound(s) 

You can read more about each of these files below.

# About Custom Animations Priority
Yes, each custom animation have own priority.
When someone interacting with entity, the first custom animation will be used that meets three criteria:
- Entity Type
- Entity Name (if present in custom animation)
- Entity UUID (if present in custom animation).

If there are some custom animations that meets the criteria, then the order is adjusted as follows:
* If custom animations are in different resource packs, then will be used custom animation from resourcepack with a higher priority will be used
* If custom animations are in the same resource pack, then will be used custom animation with the higher [priority](#priority).
* * If the priority is the same, then it's sorted based on the file path.

# About Animation Texture

# About Animation Settings

# About Animation Sound(s)



