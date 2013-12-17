HoloAccent makes use of several techniques to be able to customize the accent color. They are explained here, starting from the simpler. There are some methods that are hacks, and the strategy is to use the default techniques as possible.


### Themes & Styles

This is simply the default way to customize your android app. The HoloAccent themes extend the default android Holo themes and customize the properties to change the accent color.

Apart from overriding, it adds some attributes that you can take advantage of. See the [Pro Tips & Tricks](https://github.com/negusoft/holoaccent/wiki/Pro-Tips-&-Tricks) section for more details.

### XML drawables

As long as possible, the drawables are defined in XML, instead of using bitmaps like PNG files. "layer-list" and "shape" objets have been used mostly to define the drawables. It is not possible to use this technique for more complex drawables (like text fields or check boxes).

Drawalbes with the accent color are not defined in XML either. The reason is that the accent is defined in an attribute in the style, and this attribute can't be referenced from an XML resource. The solution to this situation is explained in the following sections.


### Drawable Replacement at Runtime

The "Resources" class is extended to override some behavior, in the AccentResources class more precisely. Like this, bitmaps can be modified or replaced at runtime, which gives a big flexibility. This is done in several scenarios:

 - **Drawable replacement**: When a drawable is referenced from XML, from a "layer-list" item for example, the system calls getDrawable(). We can just return the correct one in stead. Usually, there is a dummy drawable defined in xml (in 'res/values/ha__drawables.xml'), and it is replaced by a subclass of Drawable defined in code.

 - **Tint drawables**: For some complex drawables, instead of completely replacing the drawable, we modify the original image. It is common when there are glow effects in color, like in the CheckBox check mark. To do this, we reference the drawable in XML with a \<bitmap\> element. Then, instead of getDrawable(), openRawResource() is called, and we can process the bitmap before returning it. This is a heavy process so it is only used for border cases.


###  Split Up Drawables

In some cases, the image has to be split up in layers. For example, the checkbox is divided into two. First, there is the color layer that will be modified at runtime. Then, a layer is drawn on top of it with the details, like the shadows and and the border effects.

Also, 9-patch images can't be overriden at runtime so textview backgrounds are divided into three parts: left, right and center(stretched). Then they are referenced from an XML drawable, and the accent color is applied at runtime.


### Replace Private Resources

There are some resources that are just not accessible through themes. For example, the drawables for the overscroll glow or the divider line in dialogs. To access this resources, we can reference them by name and get the identifier that represents them.

For instance, we can get the view that represents the divider with the following code:
``` java
Resources res = Resources.getSystem();
int id = res.getIdentifier("titleDivider", "id", "android");
View divider = window.findViewById(id);
```
We are retrieving an "id", and we get the name from the layout file in the source code. Then we can change the background of the view. In other situation "drawable" is specified as resource type, in order to replace native drawables.