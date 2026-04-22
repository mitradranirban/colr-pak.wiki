# How To Create Colr V1 Masterless Variable Font

[View Video Tutorial](https://youtu.be/FaGre0CxZiw)

## Step 1: Create a `.fontra` project
- See [How to Start a new Color Font preject in ColrPak](new)

## Step 2: Draw Basic contour
- You can use a drawing as background image and trace on that.
-  Use pen tool or shape tool to draw 

![Drawing contour](images/image60.png)

## Step 3: Add Color Palette(s)

- See [How to Set Up Color Palettes in ColrPak](palette)

- You can get RGB color values from a picture by using image manipulation program like GIMP and use that value

![Setting Palette](images/image61.png)


## Step 4: Add Color V1 Layers to glyphs

- See [How To Use Visual Paint Tool to Create COLR V1 Paints](v1paint)

- You can use any type of paint as required

![Adding paint](images/image62.png)

## Step 5: Add Variation Axis

- Go to **Font** -> **Axes**

- Click on **New axis...** Button

![Adding Axis](images/image63.png)

- Add details 0f Axis, name, tag, UI name, range for the axis and press **Add new axis** button

![Entering Axis Details](images/image64.png)

- For masterless variations of Colr V1, no need to add additional sources as the contour does not chage with changing of axis, only color paint variaes.

## Step 6: Add KeyFrame Layers

- Select the glyph  whose colr v1 paint is to be modified

- Select **Designspace Navigation** tab in the left

- Move the **Font axes** slider to the desired KeyFrame Location for the axis

![Moving Slider](images/image65.png)

- Under **Glyph sources** click on the **"+"** button to add a Source  in the corrosponding axis position.

![Add Sources](images/image66.png)

- Click on the **Paint Tool** and modify paint in the layer

![Modify layer](images/image67.png)

- Repeat this for all glyphs

## Step 7: Export Font

- Go to **File -> Export As** and select either `TrueType (*.ttf)` or `Webfont(*.woff2)` as font type

![Export as](images/image68.png)

- Type the name of the font and click **Save**

![Save Font](images/image69.png)

- The Font is exported and ready to use. Colr Pak will convert each layer into ColrV1 Varstore entry creating `Masterless Variation` of color layers.







