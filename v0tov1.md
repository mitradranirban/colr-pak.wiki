# How To Modify Existing Colr V0 Font And Convert To Colr V1

[View Video Tutorial](youtu.be/Z0ovqqCvgM4)

## Step 1: Check if the color font licence allows modification

- Only use fonts where EULA allows modification, such as fonts under SIL OFL or similar open source licence 

![Licence Check়](images/image81.png)

## Step 2: Open the font in Colr Pak and Convert to UFO

- Open Colr Pak
- Drag `.ttf/.otf/.woff/.woff2`  font you want to modify and drop it into the Colr Pak Window

![Drag and Drop](images/image80.png)

- To modify as a Colr V0 font, From **File** menu, select **Save As... > UFO(*.ufo)**

![Save As](images/image82.png)

- Select the folder and File name and  click on **Save** button

![Save in  Folder](images/image82a.png)

## Step 3: Modify the UFO and Export updated Colr V0 Font

- Now Drag and Drop the `.ufo` folser in Color Pak
- Modify color layers and backup layer as necessary.

![Modify V0](images/image83.png)

- Go to **Font > Font Info** and fill up Font Details as required

![Font Data](images/image84.png)

- After all modifications are done, Export as `.ttf/.otf/.woff2`

## Step 4: Convert Colr V0 layer of a glyph into Colr V1 paints combination 
 - Open the UFO source created in Step 2 by dragging and dropping the folder in Colr Pak window
- Open the glyph to be converted by clicking of it from the **Font Overview**
- Click on **Color Layer** Panel in Right

![Color Layer Panel](images/image85.png)

- click on **→COLRv1** button at he bottom of layers

- The V0 layers are automatically converted in combination of ColrV1 Paints of Paint Solid

![Converted V1](images/image86.png)

## Step 5: Modify Paints of each layer of the glyph
- In **Color Layer** Panel, each layer is represented as a separate paint Glyph component. If you want to convert the Solid Paints into Linear Gradient, click of the **use** button beside PaintLinearGradient
- For each component, modify the  paint parameters in the Color Panel and visually using the **Paint Tool** from the **Toolbar** in top center.

![modify paints](images/image88.png)

- You can preview the glyph on canvas in all palettes present in the font using the palette selector in **Color Graph** panel in the right.

## Export Color V1 version of the font
- After you have modified all the glyphs in the font, you can export it as `*.ttf/*.woff2` for **File > Export as** menu

![export v1](images/image89.png)

- The font is compiled and is ready to use

![compilation sucess](images/image8b)










