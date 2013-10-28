(TODO: update and complete)

HoloAccent makes user of several techniques to be able to customize the accent color:

- Themes & styles:
This is simply the default way to customize your android app. The HoloAccent themes extend the default android themes and customize the properties to change the accent color.

- XML drawables:
As long as possible, the drawables were defined in XML, instead of using bitmpas like PNG files. "layer-list" and "shape" objets have been used mostly to define the drawables. It is not possible to use this technic for more complex drawables (like text fields or check boxes).

- Drawable replacement on runtime:
The "Resources" class is extended to override some behavior. Like this, bitmaps can be modified on runtime to apply the accent color and then replace them.

- Split up drawables:
In some cases, the image has to be split up. For example, the checkbox is divided into two layers. The accent color layer that will be modified on runtime and the details that will be drawn over. Also, 9-patch images can't be overriden on runtime so textview backgrounds are divided into three parts: left, right and center(stretched).