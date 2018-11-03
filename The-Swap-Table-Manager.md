This is the Swap Table Manager of SuperJSON. When opened, the [Main Menu](./The-Main-Menu) is not visible.

![The Swap Table Manager - This is the default Swap Table](https://cdn.discordapp.com/attachments/417462094082867200/508070544676093955/unknown.png)
> _Note: This does not exist in SuperJSON V4.0.0.0 or lower_

## Features List
1. [Setting Up](#setting-up)
2. [Swap Modes](#swap-modes)
    * [Rasture Swap Table](#rasture-swap-table)
    * [Texture Swap Table](#texture-swap-table)
3. [Swap Tables](#swap-tables)
    * [Swapping Colours](#swapping-colours)
    * [Previewing](#previewing)
4. [Saving](#saving)

# Setting Up
SuperJSON will load all the swapping data in the selected material automatically when you load the Swap Table Manager.

> _Note: TEV Stages require Swap Modes in order to function correctly, so there is as many Swap Modes as there are TEV Stages. New TEV Stage nets you a new Swap Mode_

# Swap Modes
Swap Modes are what link the TEV Stage to the Swap Table. There is one Swap Mode per TEV Stage, and this is important since the TEV Calculation always includes Swap Tables.
## Rasture Swap Table
This links the Rasterized colour to a swap table.
## Texture Swap Table
This links the Texture Colour to a swap table.

# Swap Tables
Swap tables are able to swap colour values to produce effects. RGBA values can be switched around using Swap Tables.
## Swapping Colours
Swapping Colours is very easy in SuperJSON. In the Top right of the Swap Table Manager is a list with RED | GREEN | BLUE | ALPHA options. Changing the options will swap the colours around
> _Note: If a colour has the same option as it's name (EX: RED = RED) that means the colour won't get switched._
## Previewing
The bottom of the Manager is dedicated to previewing the swap tables.
### Left Side
The Left side of the Preview Box represents the input RGBA Values
### Right Side
The Right side of the Preview Box represents the output RGBA Values
### Lines in the middle
These lines represent where the input colours are going. A line from the RED Input to the GREEN Output would indicate that the value in RED Is becoming the value Green.

![This indicates the GREEN & BLUE components are getting swapped](https://cdn.discordapp.com/attachments/417462094082867200/508083110231932928/unknown.png)
> _Note: This image indicates that the GREEN & BLUE Components are getting swapped_
# Saving
Switching Swap Modes/Swap Tables or closing the Manager will trigger a save