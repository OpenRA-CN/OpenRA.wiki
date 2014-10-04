## Where to start

First of all, go into your OpenRA directory and run the Editor

![](http://i57.tinypic.com/1zwnhar.png)

Since I am the author of the "crossfire" mod, I will select the crossfire mod from top right of the window that just opened up. You can feel free to select any mod. I believe that the way OpenRA has been coded, this will work with any mod, provided it has been installed, so if you are going to make a map for my mod, install that mod first.

![](http://i61.tinypic.com/a4pox2.png)

Now select any map with dimensions divisible by 8. Since this is a practice map, I will keep the dimensions very small. I recommend going for 128 x 128 at least so that you have more to do. The bigger it is, the more fun the game is.

![](http://i60.tinypic.com/11uw935.png)

now pan the view to come to the center of the map using the pan tool. There are other icons there on the toolbar which are self explanatory.

![](http://i57.tinypic.com/kbvuio.png)

Now select the construction yard (fact) from the Actors tab towards left and place it roughly in the center of the map. If you are unable to place it, be sure to deselect the pan tool first. Once placed, you can right click to deselect the construction yard.

![](http://i62.tinypic.com/f3b408.png)

Now we will insert 4 waypoints. The order is not that important, just place the points and save the map. You can give it any name and right now I am giving it the name of tutorialmap. Make sure that you note down the place it is being saved.

![](http://i62.tinypic.com/2emdbhz.png)

Now open the crossfire mod folder (or any other mod for which you are making the map) in another window then open the maps folder and create a new folder. Name it tutorialmap and open it. Your map file is basically an archive containing two files: map.bin and map.yaml. You can open the files with any archiving software like winrar and extract the contents to the tutorialmap folder. 

![](http://i62.tinypic.com/2evq62o.png)

The map.bin contains the map resources while the map.yaml contains the definition of these resources. Now create a text file and rename it as "tutorial.lua". This will be our code file and will contain all the scripts required to make the map work.

![](http://i60.tinypic.com/14m6hpy.png)

## map.yaml


