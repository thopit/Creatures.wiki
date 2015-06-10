##Overview

![Main view of creatures](http://i.imgur.com/SWLUHUf.png)
The main view is divided in two parts: On the left side there is the graphical display of the world. You can see creatures moving around as well as food. The left number above a creature is it's age, the right number it's energy. 
On the right side of the view you can change the speed and see some basic information about the world.

##Handling
You can drag the mouse to move the display and scroll your mouse wheel to zoom.
The speed of the simulation can be change with the slider on the right or via + and - on the keyboard.

In the **File** menu you can save gathered statistics in a CSV-file.
In the **Creation** menu a new world and new creatures can be added. In the creation of several creatures you can give a base-value and a variation for attributes (A base-value of 100 with variation of 10 means values of 90-110 are possible)

##Statistics
![Statistics view](http://i.imgur.com/AvEgSrA.png)
In the **Statistics** menu you can see statistics in a graph. A right click on the graph will show more options. Selecting an area in the graph will zoom inside that area. Selective display of single variables will be added in the future.

##Code overview
###Class diagram
You can get a more detailed overview of the structure of the code here: [Class diagram](https://github.com/thopit/Creatures/wiki/Class-diagram)
###Creature
The inheritable properties of a creature can be seen here: [Creature](https://github.com/thopit/Creatures/wiki/Creature)