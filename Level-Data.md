# Level Data

Level data is stored in a text file that is read by the game line by line. 

Example:

```
64
64
10
10
1
1
0#assets/tiles.png#0#0
1#assets/tiles.png#1#0
---
1#1#1#1#1#1#1#1#1#1
1#0#0#0#0#0#0#0#0#1
1#0#0#0#0#0#0#0#0#1
1#0#0#0#0#1#0#1#0#1
1#0#0#0#0#1#0#0#0#1
1#0#0#0#0#1#0#1#0#1
1#0#0#0#0#0#0#0#0#1
1#0#1#1#1#0#0#1#0#1
1#0#0#0#0#0#0#0#0#1
1#1#1#1#1#1#1#1#1#1
***
1#1#1#1#1#1#1#1#1#1
1#0#0#0#0#0#0#0#0#1
1#0#0#0#0#0#0#0#0#1
1#0#0#0#0#1#0#1#0#1
1#0#0#0#0#1#0#0#0#1
1#0#0#0#0#1#0#1#0#1
1#0#0#0#0#0#0#0#0#1
1#0#1#1#1#0#0#1#0#1
1#0#0#0#0#0#0#0#0#1
1#1#1#1#1#1#1#1#1#1
```

The format is as follows:

```
tile width
tile height
map width (in tiles)
map height (in tiles)
player start x (in tile coords)
player start y (in tile coords)
tile index # tile sheet path # x position in tile sheet # y position in tile sheet
.
.
.
--- (end point for tile sheet reading)
tile map data (separated by #)
.
.
.
*** (end point for map data reading)
collision map data (separated by #)
.
.
.