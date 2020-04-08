You can trace electrode tracks in Lasagna with `Plugins` > `Annotation plugins` > `Add line plugin`. 
On an Apple laptop you will [need an external mouse](https://github.com/SainsburyWellcomeCentre/lasagna/issues/199). 
Please report any crashes or other issues with this procedure. 

## Steps

### Load image stacks
Your image data must be in the form of a TIFF stack or MHD file and must fit into RAM. 
If your data are a series of TIFFs produced by [StitchIt](https://github.com/SainsburyWellcomeCentre/StitchIt) they can be converted to a stack by running [stitchedPlanesToVolume](https://github.com/SainsburyWellcomeCentre/StitchIt/blob/master/code/stitchedStackManipulation/stitchedPlanesToVolume.m). 
You may also work with the 25 micron stacks in `downsampledStacks_25`, although these are much lower resolution. 

* Load the image stacks with `File` > `Load ingredient` > `New image stack`. The whole stack is loaded into RAM. During loading the GUI [is unresponsive](https://github.com/SainsburyWellcomeCentre/lasagna/issues/213). Just wait and it will load. 
* You may load multiple channels one after the other and they will be automatically be overlaid in different colours. 
* If you see nothing when the images are loaded, just change the look-up table by dragging the slider box in the histogram. 
* Lasagna assumes samples are isotropic. Say your data were acquired at 5x5x20 microns. To get square images you should go to the Axis tab and set "View 2" to 4 and "View 3" to 0.25.
If you are working with the isotropic 25 micron files, then all three boxes should be "1".


### Starting the plugin
* Start the plugin: `Plugins` > `annotation_plugins` > `add_line_plugin`
* Click on the "Points" tab in the main Lasagna window.
* Select "Piecewise" from the drop-down selector box under Add/Remove, this will join the points you click with straight lines. You can also select "3D line", which fits a straight line to the points you click. 

### Exploring the stack
Scan through the stack to get a feel for where the track is. 
Following the instructions in [Navigating data](https://github.com/SainsburyWellcomeCentre/lasagna/wiki/Usage-instructions) to pan, zoom, and slice the data. 
Note that with the plugin started, a left-click will add a point but you can still click and drag without adding a point. 
The autofluoresence may well look grainy, but the tracks should be bright. 

### Tracing a track 
* If you have multiple tracks, name your first track in the GUI. 
* Use left-click to place the first point at the brain surface where the electrode entered. You may click on any of the axes, but the coronal plane may be easiest.
* Continue scrolling through the brain and adding points. New points are appended to the end of the line.
* You can extend the range of depths over which the line and points are visible by altering the "z-spread" values. Separate values for each axis. Likely you will want larger Z-spread numbers for the non-coronal views.
* You change the colour of the points or lines by clicking on the "ingredient" in the list (the points are called "addLine_currentLine") then changing the color, line width, etc, with the options below. The line is "addLine_fit_currentLine. We are aware this is naming system is not intuitive. 

### Modifying the track
* If you make a mistake, you can **delete** a point by selecting the ""Remove" radio button. The highlighted point nearest the mouse will be removed when you right-click. Return to "Add" mode when done. 
* You may go back an insert points between others by right-clicking on a point. It now becomes highlighted. You can highlight a different point, again with a right-click, if needed. You may cancel insert mode by right-clicking again near the highlighted point. The next point you add by left-clicking will be added between the highlighted point and the one before it. 

### Committing the track
Once you are happy with the track hit "Add it!" in the add_line_plugin GUI. The points and fit will change colour and be named according to the name you previously entered in the plugin window. 
Save the track by right-clicking on the **line fit** ingredient.
This will save interpolated points (one point per pixel).
You don't need to save the points you clicked, they aren't important. 
Save tracks as you create them. 
To begin a new line, [enter a new name for the trace in the plugin GUI](https://github.com/SainsburyWellcomeCentre/lasagna/issues/210) and start clicking on a new track.

### Re-loading data
You can currently re-load data via the main Lasagna GUI by doing `File` > `Load ingredient` > `Sparse Point Read`. 
This shows the clicked points not the line.
Currently there is no option to show the data in line form. 
Note that the origin pixel is the top left corner of the first plane. 