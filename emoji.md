# How To Create Animated Color Emoji using PaintTransform

[view video tutorial](https://youtu.be/pkgm7viQ6Lo)

## Step 1 - Create a `.fontra` font project
- See [how to create a new font](new) and set up names and matrices
- For Animation create a variable axis ANIM with default at  0 and max at 100. See [hoe to create v1 variable font](v1vf) for detail procedure
- [Set up color palette](palette) with colors you would need in  your emoji.

## Step 2 - Create a blank glyph with name and code point of the emoji
- Open glyph edit view
- Select Text Tab in left, enter the unicode code of the emoji starting with a slash, such as `/u1F970`
- The placeholder emoji will be shown in you editor - click on it and click **Create**

![creating glyph](images/image70.png)

## Step 3- Draw the component glyphs

- Using the fontra drawing tools, create component glyphs which can be used in multiple emojis, such as a big circle for face, small circle for eyes, smile, heart etc

![creating component glyphs](images/image71.png)

- You may add color paint to the component glyphs, if you plan to use any of them as a stand alone emoji, such as heart

## Step 4 - Adding the Color Paint Components in emoji glyph

- You need not draw any contour in the emoji glyph you created in step 2

- From Color Panel, click on **v1** button to create Color v1 layer

- Right Click and select **Add Paint** from the shortcut menu

![adding paint](images/image72.png)

- Select the component glyph you want to use as a paint and press **Add**

![selecting paint component](images/image73.png)

- For Face we will use Radial Gradient from center to periphery. Click on use button against Radial Gradient. Set Parameters like color index, alpha, centers of gradient, diameter of gradient, color stops etc using Color Panel and Paint tool

![Setting face gradients](images/image74.png)

## Step 5- Modifying components using Paint Transform

- Add other components like eyes, smile, blush (reuse eye with transperency), smile using the Right Click -> **Add Paint** menu
- After adding the component paint, click on **use** button against `PaintTransform` 

- in Color Panel, change the color by entering the color index number and change tranparency alpha value to anything from 0(fully transparent) to 1 (fully opaque)

![Transforming color](images/image75.png)

- Drag the component in position by dragging left lower handle in paint tool

![Drag paint](images/image76.png)

- Component paint can be resized and and skewed using handles of the paint tool and also by entering values in panel.

![Resize paint](images/image77.png)

## Step 6 - Creating the Variable Layer

- See [how to create v1 variable paint layer](v1vf)

![Create second layer](images/image78.png)

- Each Component's size, position, skew, color index, alpha and paint parameters can be changes in the other keyframe layer

![changing paints for animation](images/image7a.png)

- Check how the animation is working by moving the axis slider in Designspace navigation panel.

## Step 7 - Export the font
- After all emojis and their animations are done, select **File -> Export As...** and export `.ttf` or `.woff2`

![Exporting webfont](images/image7b.png)

You can now use the animated emojis in your website using suitable css
![Font in action](images/image79.png)








