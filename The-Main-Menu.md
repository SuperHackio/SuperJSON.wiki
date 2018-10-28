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
3. Colour Editing
    * Material Colours
    * Ambient Colours
    * TEV Colours
    * KONST Colours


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