# How To Create a Color V0 Variable Font

[View Video Tutorial](https://youtu.be/RguWeBvvZ-U)

## Step 1: Create a `.designspace` Project

- Click the **New Font...** button and select `.designspace` as the project type.

![Creating Designspace](images/image31.png)

## Step 2: Fill in Font Details

- Fill in the font details as indicated in [New Font Project](new).

![Font Details](images/image32.png)

## Step 3: Set Up Variable Axes

- From the **Font** menu, select **Axes**.
- Click the **New Axis...** button.
- Fill in the axis details:
  - **Name**
  - **OT Tag**
  - **UI Name**
  - **Type**: Continuous or Discrete
  - **Minimum**
  - **Default**
  - **Maximum**

> Note: For a custom axis, the 4-letter tag should be in uppercase.

![Axis Set up](images/image33.png)

## Step 4: Create Masters

- From the **Font** menu, select **Sources**.
- Add a master for each end of an axis.
- Also add a master for the default of an axis if the default is not at one end.
- A master can be the default for multiple axes.

![Master creation](images/image35.png)

## Step 5: Create Base Glyphs

- Use the Fontra drawing tools from the toolbar, such as the **Draw Tool** or **Shape Tool**.
- Create backup glyphs for each master.
- If you need outline variations between masters, such as for weight or width axes, do that at this stage.

![Base glyph creation](images/image36.png)

## Step 6: Create and Copy Color Palettes

- Load the default master UFO file by dragging and dropping the UFO folder into the ColrPak app.
- [Set up color palette(s)](palette) in it.
- Palette data is stored in the `lib.plist` file of the UFO.
- Copy the `lib.plist` from the default UFO and paste it into **_all other_** master UFO folders using your file manager.

![Copying lib.plist](images/image37.png)

## Step 7: Create Color V0 Variation

- [Create Color V0 layers and glyph layers](v0layers) in all UFO masters.

![Glyph layers](images/image38.png)

- Make the necessary variations in the color layers between masters according to the intended variation.

![color layer variations](images/image39.png)

## Step 8: Export the Color Variable Font

- Open the designspace file in ColrPak after all color layers in all masters are complete.
- Select the **File** menu.
- Click on **Export As**.
- Select `.ttf` as the file type in the dialog.
- Enter the name of the font file and export.

![Font Export](images/image3b.png)

The Color Variable Font file is exported.

## Important Note

> [!Note] For variable COLRv0 export, all source UFOs should contain the same palette metadata in `lib.plist`.
>  Use the latest version of ColrPak for proper generation of variable color font.
