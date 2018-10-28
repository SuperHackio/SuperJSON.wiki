This is the Texture Header Editor for SuperJSON. When opened, the [Main Menu](https://github.com/SuperHackio/SuperJSON/wiki/The-Main-Menu) is not visible.

![The Texture Settings Menu - It would appear a Water-Related Texture is loaded](https://cdn.discordapp.com/attachments/417462094082867200/506202527558270976/unknown.png)

## Features List
1. [Setting Up](#setting-up)
2. [Changing Textures](#changing-textures)
3. [Texture Settings](#texture-settings)
    * [Texture Name](#texture-name)
    * [Texture Format](#texture-format)
    * [Wrapping](#wrapping)
    * [Filtering](#filtering)
    * [LOD Settings](#lod-settings)
    * [Alpha Setting](#alpha-setting)
    * [Attach Palette](#attach-palette)
4. [Using Pre-Made Settings](#using-pre-made-settings)
5. [Saving](#saving)

# Setting Up
These settings are loaded if a TextureHeader.json is located next to the loaded Material.json. If the TextureHeader.json does not exist, default settings will be applied. 
# Changing Textures
The top right of the menu has two buttons each with a triangle on them. `[<] [>]` Use these to switch textures.
> _Note: The cycle of these settings goes for all the textures, not just the ones in the selected material_
# Texture Settings
Each texture has some settings that change how it looks and acts. This section will cover all of these.
## Texture Name
This is the name of the Texture. Pretty self-explanatory.
### About the [+] button
This is the "Select Image" button. Pressing it will will get you to load an image.
> _Note: Available formats are:_
>    * _**SuperJSON V1.0.0.0**_
>        * _Portable Network Graphic (.png)_
## Texture Format
This is the format of the texture.
> _InSYghts: Formatting information:_
>    * _**[I4]**_
>        * _Greyscale_
>    * _**[I8]**_
>        * _Wide Greyscale_
>    * _**[IA4]**_
>        * _Greyscale with Transparency_
>    * _**[IA8]**_
>        * _Wide Greyscale with Transparency_
>    * _**[RGB565]**_
>        * _Colour_
>    * _**[RGB5A3]**_
>        * _Colour with Transparency_
>    * _**[RGBA32]**_
>        * _Wide Colour with Transparency_
>    * _**[CMPR]**_
>        * _Compressed_

> **Tip:** Forget which does what and don't want to come back here? Hover your mouse over the selected format to see what it supports.

> _Note: SuperBMD will change the image based on what format you chose here_

## Wrapping
There are two wrapping settings: Horizontal Wrap & Vertical Wrap. Both of these have the same values available.
> _InSYghts: Wrapping information:_
>    * _**[ClampToEdge]**_
>        * _The Texture won't repeat_
>    * _**[Repeat]**_
>        * _The Texture will repeat_
>    * _**[MirroredRepeat]**_
>        * _The Texture will repeat after inverting_

> **Tip:** Forget which does what and don't want to come back here? Hover your mouse over the selected wrapping to see what it does.

## Filtering
There are two filtering settings: Min Filter & Mag Filter (AKA Max Filter)
> _Note: Some options only apply to textures with MipMaps_
### Min filter
There are several options for this
> _Direct-ly to you: Filter modes information:_
>    * _**[Near]**_
>        * _The Texture will appear pixelated_
>    * _**[Linear]**_
>        * _The Texture will appear blurry_
>    * _**[NearestMipmapNearest]**_
>        * _The Texture will appear pixelated & sharp between Mipmaps_
>    * _**[NearestMipmapLinear]**_
>        * _The Texture will appear pixelated & smooth between Mipmaps_
>    * _**[LinearMipmapNearest]**_
>        * _The Texture will appear blurry & sharp between Mipmaps_
>    * _**[LinearMipmapLinear]**_
>        * _The Texture will appear blurry & smooth between Mipmaps_
### Mag filter
There are only two options for this
> _Direct-ly to you: Filter modes information:_
>    * _**[Near]**_
>        * _The Texture will appear pixelated_
>    * _**[Linear]**_
>        * _The Texture will appear blurry_

## LOD Settings
These settings are irrelevant if you aren't using MipMaps.
### LOD Min
The largest image (Lowest mipmap level) the image will go
### LOD Max
The smallest image (highest mipmap level) the image will go
### LOD Bias
When using mipmaps, textures may become blurry if the texture LOD result is larger than expected
and small mipmaps are referenced. To adjust for this, the LOD bias feature exists.
This will need to be changed if you don't like the first result.
> _Note: This value is clamped between -4.0 & 3.9_
## Alpha Setting
0 means "Don't use Alpha" while anything higher means "Use Alpha"
## Attach Palette
This will make the image a paletted image
> _Note: At this time, SuperBMD does not support Paletted images_

# Using Pre-Made Settings
In the bottom right corner of the Menu, there is a button that reads "Open JSON" Clicking it will prompt you to select a TextureHeader.json<br>
Once you have selected a TextureHeader.json, SuperJSON will check and see if there's a Setting in the JSON that matches the current texture name. If so, it will automatically select it for you so all you have to do is press "Add `Texturename` to Project"

![Loading Nintendo's settings for WaterWave](https://cdn.discordapp.com/attachments/417462094082867200/506247812980146177/unknown.png)

# Saving
Closing the menu or changing textures will trigger the settings to be saved to your project