## 1. Define and create colors for your design

**For Sketch 69+**

Add [Color Variables](https://www.sketch.com/docs/styling/#color-variables) to your document or to your library and don't forget to give them a unique name (default hex color names are not supported).

![](https://res.cloudinary.com/edev/image/upload/v1603715645/sketch-dark-mode/CleanShot_2020-10-26_at_13.33.44.png)

**For previous versions**

Add [Color Presets](https://www.sketch.com/docs/styling/#presets) to your document or to your [Library document](https://www.sketch.com/docs/libraries/#how-to-create-library-presets) and don't forget to give them a unique name (default hex color names are not supported).

![](https://res.cloudinary.com/edev/image/upload/v1587293216/sketch-dark-mode/Screenshot_2020-04-19_at_12.45.38.png)

## 2. Use your colors in the layers of your document

It is important that you use the colors you previously defined in the layers of your document since the plugin will not take into account colors other than Color Variables or Color Assets.

## 3. Create a color palette for the dark mode version

Head to _Plugins_ > _Sketch Dark Mode_ > _Manage Palette..._ or press <kbd>Shift</kbd> + <kbd>Cmd</kbd> + <kbd>P</kbd>

If you followed step one correctly, you'll see a window where you can assign a color value to each variable/preset, the colors on the right side will be part of the palette for the dark mode version of your design.

![](https://res.cloudinary.com/edev/image/upload/v1588783393/sketch-dark-mode/Screenshot_2020-05-06_at_18.42.39.png)

To use Library colors instead, just press the gear button at the top and select `Library colors` and then choose the Library you prefer.

Save the palette.

## 4. Generate the dark mode version of your design

When you finish creating the color palette you will be ready to generate the dark version of your design!
You have two options to do so:

#### Generate the dark mode version of your current page

Head to _Plugins_ > _Sketch Dark Mode_ > _Generate Dark Mode for Selected Page_ or press <kbd>Shift</kbd> + <kbd>Cmd</kbd> + <kbd>D</kbd>

#### Generate the dark mode version of selected artboards
Head to _Plugins_ > _Sketch Dark Mode_ > _Generate Dark Mode for Selected Artboards_ or press <kbd>Shift</kbd> + <kbd>Cmd</kbd> + <kbd>B</kbd>

Done 🎉!

## Tips and tricks

##### Skip layers

If you want to keep the style of some layers in your design, this is that the style doesn't change in the dark version, you can use `[skip-dark-mode]` as part of the layer's name. The plugin won't change the style of layers with a name that includes that text string.

![](https://res.cloudinary.com/edev/image/upload/v1596371808/sketch-dark-mode/CleanShot_2020-08-02_at_14.36.19.png)

> Pro Tip: If you use `[skip-dark-mode]` in a Group, all the layers inside will be skipped as well so you don't need to do it again for every inner layer ;)

##### Work with gradients

From version 2.3.0 this plugin supports [gradients](https://www.sketch.com/docs/styling/#gradients), this means that now you can use Color Varlaibles (or Color Asset if you're not running Sketch 69 or above) in your gradients in order to generate a dark mode version for your gradients as well ;)

To make this work properly, you have to make sure of using a Color Variable (or Color Asset if you're not running Sketch 69 or above) on each point of your gradients. You can add as many points you want and it works for linear, radial and angular gradients.

_Please note that you have to use Solid Color Assets, not Gradient Assets._