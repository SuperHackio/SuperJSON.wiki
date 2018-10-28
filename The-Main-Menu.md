# The Main Menu
This is the main control center of SuperJSON.

![The Main Window with a material file loaded. It appears to be from Gusty Garden Galaxy](https://cdn.discordapp.com/attachments/417462094082867200/505913348316069889/unknown.png)

## Features List
1. [File Management](#file-management)
    * [Open](#open)
    * [Save](#save)
    * [Export](#export)
2. [Material Listing](#material-listing)
    * [Material List](#material-list)
    * [Adding/Removing Materials](#addingremoving-materials)
    * [Renaming Materials](#renaming-materials)
3. [Colour Editing](#colour-editing)
    * [Material Colours](#material-colours)
    * [Ambient Colours](#ambient-colours)
    * [TEV Colours](#tev-colours)
    * [KONST Colours](#konst-colours)
4. [Culling](#culling)
5. [Dithering](#dithering)
6. Texture Slots
    * Adding Textures
    * Removing Textures
7. Other Menus
    * TEV Stages
    * Indirect Stages
8. The Progress Bar


# File Management
SuperJSON has 3 main types of file Management: **Open** a JSON | **Save** a JSON | **Export** a JSON. This section will cover all of these.
## Open
Clicking this button will prompt you to select the Material.json
> _Note: The Material.json will not load if it is formatted incorrectly_

## Save
Clicking this button will prompt you to choose a location and filename to save the Material.JSON
>_Note: When saving, 2 files are written at the same time, you'll get a warning for overwriting the first file, but not the second, so be careful!_

## Export
Clicking this button will prompt you to save your Material.json (See [Saving](#save)). After saving, it will scan for missing textures and take you to the Export Menu.
>_Note: You won't be able to export if there are missing textures!_


# Material Listing
SuperJSON has a fairly easy material interface, but seeing as it's a thing, it needs some explanations for the ones who are not-as-educated yet. This section will cover all the features.
## Material List
This is the leftmost box in the Main Menu. It lists every material you have loaded at any point in time. You can select a material simply by clicking it. When you click it, a few things happen, the more notable one is the 8 boxes on the right of the Main Menu. Those are the selected material's **Textures**. The next things that change, are the **Colours** located in the middle of the Main Menu.
> _Note: It's been reported that material.json has more materials than fit on screen. Fear not, as when you have more than 20 materials, a scrollbar will appear automatically_

## Adding/Removing Materials
Just above the Material List are two buttons: [+] & [-] The Add button & Remove Button.
### Adding a material
Pressing the Add button will prompt the "Open Material.json" to appear, where you can select a different material.json. Once you select the new material.json, the new materials will get added after the materials that are already present.
### Removing a material
Pressing the Remove button will disable the Material List and delete the selected material. Once it has finished deleting, the Material List will re-enable itself.
> _Note: A deleted material is gone forever, so be aware of which material you have selected when you press Remove_

## Renaming Materials
Just under the Material List is a text box that displays the selected material's name. Changing the text will change the material name.
> _Note: Spaces are not allowed in material names, they will be replaced with underscores_
### Linking these materials to your model
To link a material to your model, you must have a material of the same name on your model. For example, if your model has a material called "Grass" the material name in SuperJSON should also be "Grass".
> ___Warning! Having two materials with the same name could possibly have unintended side effects___


# Colour Editing
There are 4 types of colours: 2 Material Colours | 2 Ambient Colours | 4 TEV Colours | 4 KONST Colours. Each of these colours can affect your material in different ways, but first here is how to edit them.
## Material Colours
The Material Colours have a HEX colour input and a Colour Picker GUI for you to choose from. The Colour Picker GUI is accessed with the button just right of the Material Colour Slot list.
> _Note: You can use the [-] button to the left of the Colour Picker GUI button to delete the 2nd Material Colour. You can add it back with the [+] button on the right of the Colour Picker GUI button_
# Ambient Colours
The Ambient Colours have a HEX colour input and a Colour Picker GUI for you to choose from. The Colour Picker GUI is accessed with the button just right of the Ambient Colour Slot list.
> _Note: You can use the [-] button to the left of the Colour Picker GUI button to delete the 2nd Ambient Colour. You can add it back with the [+] button on the right of the Colour Picker GUI button_
# TEV Colours
The TEV Colours have a HEX colour input and a Colour Picker GUI for you to choose from. The Colour Picker GUI is accessed with the button just right of the TEV Colour Slot list. The alpha can be changed with the number just right of the Colour Picker GUI button.
> _Note: TEV Colour editing is very buggy at the moment_
## KONST Colours
The KONST Colours have a HEX colour input and a Colour Picker GUI for you to choose from. The Colour Picker GUI is accessed with the button just right of the KONST Colour Slot list. The alpha can be changed with the number just right of the Colour Picker GUI button.



# Culling
There are 4 different culling modes: None | Front | Back | Both
### None
Show both sides of a face
### Front
Show the Backside of a face
### Back
Show the Frontside of a face
### Both
Don't show the face at all

> __Tip__: If you are modeling in Blender, you can view your model as if it were using the BACK cull mode by pressing [N] and checking the "Backface Culling" option in the Shading area. [More Info](https://docs.blender.org/manual/en/latest/editors/3dview/properties/shading.html#shading-panel)


# Dithering