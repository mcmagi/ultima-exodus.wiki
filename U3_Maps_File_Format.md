There are thirteen files that are used to construct maps in the game:

* SOSARIA.ULT - Overworld of Sosaria
* BRITISH.ULT - Castle of Lord British
* EXODUS.ULT - Castle of Death
* LCB.ULT - Britain
* YEW.ULT - Yew
* MOON.ULT - Moon
* GREY.ULT - Grey
* DEVIL.ULT - Devil Guard
* MONTOR_E.ULT - Montor East
* MONTOR_W.ULT - Montor West
* DEATH.ULT - Death Gulch
* DAWN.ULT - Dawn
* AMBROSIA.ULT - Ambrosia

Which are composed of the following sections:

    0x0000-0x0FFF - map data
    0x1000-0x100F - talk index table
    0x1010-0x110D - talk data
    0x110E-0x1227 - ????

Map Data
========

A map consists of a 64x64 array of tiles.  Each byte in the map data is a multiple of 4 and represents a tile in a SHAPES file.  In order to determine the tile it references, it must be divided by 4 (or bit shifted twice to the right).  The resulting value is the tile index.

For example, a byte in the file with value 08 is divided by 4 to equal 02 and thus references the "brush" tile.

Data is organized by row, which each successive row following the previous.  With each byte indexed sequentially, the mapping would look as follows:

    row 0 - 00 01 02 03 04 ... 3D 3E 3F
    row 1 - 40 41 42 43 44 ... 7D 7E 7F
    ...


Talk Index Table
================

This is 16 byte section that contains a series of 8 16-bit offsets to message strings (talk data) used on the map.  The offsets are relative to the start of the talk index table.

Note that in SOSARIA.ULT this section is empty (all zeroes).


Talk Data
=========

This is a 253 byte section that contains all the message strings (talk data) used on the map.

Note that in SOSARIA.ULT this section is empty (all zeroes).


Unknown
=======

I do not currently know what lies in the 282 byte section beyond the talk data.  I suspect it may have something to do with the types and locations of npc's and monsters on that map.