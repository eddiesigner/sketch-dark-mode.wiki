This plugin is very easy to use, just follow this guide to get optimal results.

# How to generate a dark mode from any design

### 1. Add color presets to your document or to your Library

It's very important that you assign an unique name to each color (default hex values are not allowed) and that the elements of your design use those colors. More info about color presets here:

* https://www.sketch.com/docs/styling/#presets
* https://www.sketch.com/docs/libraries/#how-to-create-library-presets

![](https://res.cloudinary.com/edev/image/upload/v1587293216/sketch-dark-mode/Screenshot_2020-04-19_at_12.45.38.png)

### 2. Create a color palette for the dark mode version

Head to _Plugins_ > _Sketch Dark Mode_ > _Create Palette..._ or press <kbd>Shift</kbd> + <kbd>Cmd</kbd> + <kbd>P</kbd>

If you followed step one correctly, you'll see a window where you can assign a color value to each preset, the colors on the right side will be part of the palette for the dark mode version of your design.

![](https://res.cloudinary.com/edev/image/upload/v1588783393/sketch-dark-mode/Screenshot_2020-05-06_at_18.42.39.png)

To use Library colors instead, just press the gear button at the top and select _Library colors_ and then choose the Library you prefer.

Save the palette.

### 3. Generate the dark mode version of your page (or artboard)

When you finish creating the palette you can generate the dark version of your design!
You have two options:

#### Generate the dark mode version of your current page

Head to _Plugins_ > _Sketch Dark Mode_ > _Create Dark Mode Page_ or press <kbd>Shift</kbd> + <kbd>Cmd</kbd> + <kbd>D</kbd>

#### Generate the dark mode version of selected artboards
Head to _Plugins_ > _Sketch Dark Mode_ > _Create Dark Mode Artboard_ or press <kbd>Shift</kbd> + <kbd>Cmd</kbd> + <kbd>B</kbd>

Done 🎉!

### Tips and tricks

##### Skip layers

If you want to keep the style of some layers in your design, this is that the style doesn't change in the dark version, you can use `[skip-dark-mode]` as part of the layer's name. The plugin won't change the style of layers with a name that includes that text string.

![](https://res.cloudinary.com/edev/image/upload/v1596371808/sketch-dark-mode/CleanShot_2020-08-02_at_14.36.19.png)

##### Work with gradients

From version 2.3.0 this plugin supports [gradients](https://www.sketch.com/docs/styling/#gradients), this means that now you can use Document Color Assets or Library Color Assets in your gradients in order to generate a dark mode version for your gradients as well ;)

To make this work properly, you have to make sure of using a Document Color Asset or a Library Color Asset on each point of your gradients. You can add as many points you want and it works for linear, radial and angular gradients.

_Please note that you have to use Solid Color Assets, not Gradient Assets._