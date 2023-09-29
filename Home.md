## Project Minimalist Wiki

Welcome to Project Minimalist Wiki!

I will explain about the project files and how you can easily edit or create your own element for your osu! skin.

## Overview

#### Prerequisites: 

1. Downloading the osu! skin and figma project files.

2. Importing skin into osu! and opening the skin file directory.

3. Signing up and installing Figma Desktop. (recommended)

4. Importing project file into figma.

#### Explanation:

1. Explanation of what's included in the project file.

2. Explanation of which layers can be edited and exported.

3. Explanation of color and effect local styles.

#### Figma:

1. Navigating in Figma.

2. Editing elements and properties in Figma.

3. Creating new groups, frames, elements in Figma.

4. Configuring and exporting elements in Figma.

#### Finding your colors:

1. Color palette overview.

2. Choosing colors and shades using the palette.

3. Applying colors to local styles.

#### Skin.ini:

1. Finding and opening skin.ini from file explorer.

2. Explanation of skin.ini variables and syntax.

3. Editing colors and overlap values.

#### Testing the skin:

1. Applying skin changes in osu!

2. Testing gameplay and looking for problems.

#### Troubleshooting:

1. Common problems and fixes.

2. Creating issue in github.

#### FAQ:

1. Common faq.

## Prerequisites

#### Downloading the osu! skin and figma project files.

Download the latest skin and project files from [releases](https://github.com/PopCat19/Project-Minimalist/releases) 

#### Importing skin into osu! and opening the skin file directory.

Import the skin into osu! stable by opening the osk file. 

Next, open the options menu and navigate to the skin section on osu! 

Click "Open Skin Folder" button in the menu to open the skin folder in file explorer. 

This folder will be the destination for exporting elements from figma. 


#### Signing up and installing Figma Desktop. 

Create an account in [figma](https://figma.com/downloads) (log in if you already have one) and download figma desktop app. 

#### Importing project file into figma.

Import the project file in figma by clicking on "Import design file" at the top right in the home page. Double-click the project to open it.

## Explanation

#### What's included in the project file?

The project files includes all elements used in the skin. You can create, modify, and export elements.

In the project file, there are three pages. You're probably looking at the "Guides" page after importing the design file.

- The guides page will explain some stuff you can do in figma. 

- The Gameplay Elements page contains all skin elements, you can navigate to it by clicking "Gameplay Elements" on the top left pages menu.

- The "Risk-Free Sandbox" page lets you experiment and modify layers without ruining the main elements. 

#### What layers can be edited and exported?

The layers without spaces in the name can be edited and exported to the skin folder. 

#### What are color and effect styles?

The color and effect styles are on the right menu; it will appear when unfocused. 

You can edit styles and it will apply to all elements with that style just like a component. 

There are also text styles, which is currently not being used.

## Figma

#### Navigating in Figma

To navigate around the page, hold the middle mouse button or `space` and move your mouse to move around the space.

Use the scroll wheel on mouse or `+` /` -` on keyboard to zoom in and out. `shift` + `1` will zoom to fit all elements.

#### Editing elements and properties in Figma

To edit a element, select the element from the layer menu and edit using the right properties menu.

You can also transform an element by hoving your cursor near the edge of the element boundary box and dragging them. 

Hovering your cursor on the corner edge allows you to rotate.

Hold `shift` to resize in the current aspect ratio. Hold `alt` to mirror scaling on the opposite side.

#### Creating new groups, frames, elements in Figma

At the top toolbar, select the frame icon (#) to create a frame. Frames are like a shape and a container. I recommend using frames over shapes.

To create a group, select two layers by holding `shift` or `ctrl` key and clicking two or more layers. 

Press `ctrl` + `G` to create a group.

You can also create a frame by pressing `ctrl` + `alt` + `G`.

#### Configuring and exporting elements in Figma

When any layer is selected, the right menu will show the layer properties. 

On the bottom of the properties menu, the export section will show.

First, Click + on the export to create a new one. 

Click + again to create 2x scale export option above the 1x scale option and configue 2x to be 0.5x. 

Then, rename the 1x suffix to `@2x` and remove the 0.5x suffix.

Finally, click the export button and navigate to your skin folder to set it as the destination folder. 

If the file manager prompt you to replace the two files, let it proceed.

## Finding your colors

#### Color palette overview

In the `Gameplay Elements` page, you will find a neat color palette on the right. It shows hex codes on each cubes and stuff.

You can use that color palette to help pick and customize the color styles.

There are also some text next to the palette to help you pick your colors.

#### Choosing colors and shades using the palette

Choose a row of colors you want to use from the color palette. 

Once you found one, on that row, look at the 88% and 64% level color. 

These numbers represent the lightness and saturation. Use 88% as primary and use 64% as secondary. 

For example, 88% for blue is `C2C2FF` while 64% for blue is `4747FF`.

#### Applying colors to local styles

Once you found the colors you like with the 88% and 64% levels, remember the 88% hex code and 64% hex code. 

Unfocus any layer to show the local styles menu on the right. 

Click `Primary 100%` and replace the current hex value to your 88% hex code. 

Do the same on `Primary 80%` without changing the opacity values. 

**The opacity corresponds to the percentage in the name, please refrain from modifying it.** 

On `Secondary 100%` and `Secondary 32%`, replace their hex values to your 64% hex code. 

The `Sub-Base` and `Base` styles, replace the **first hex code** with your 64% hex code and do the same for `Base` color style. 

**Do not change the second hex code unless you want light mode.**

Here is an example of what it would look like for blue:
```
White
FFFFFF (100%)

Primary 100%
C2C2FF (100%)

Primary 80%
C2C2FF (80%)

Secondary 100%
4747FF (100%)

Secondary (32%)
4747FF (32%)

Secondary 8%
4747FF (8%)

Sub-Base
4747FF (16%)
000000 (96%)

Base
4747FF (8%)
000000 (100%)

Black 100%
000000 (100%)

Black 80%
000000 (80%)
```