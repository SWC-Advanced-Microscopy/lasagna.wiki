## Overview
Lasagna is written using PyQt5. 
The GUIs are produced in Qt Designer and converted using `pyuic`.
Source files should adhere to the [PEP8 standard](https://www.python.org/dev/peps/pep-0008/). 


## Startup
Lasagna is designed to modular and can be extended in three main ways:
 * Writing new "IO plugins", which define how data are loaded.
 * Writing new "Ingredients", which define how data are displayed.
 * Writing new "plugins" that add functionality to Lasagna by performing operations upon loaded Ingredients.


## IO Loaders
The IO loader plugins are modules or classes that live in `lasagna/lasgna/io_libs` (But see [Issue 201](https://github.com/SainsburyWellcomeCentre/lasagna/issues/201). 
Available loaders are:
* `image_stack_loader.py` is a module which loads MHD (raw) and TIFF into Lasagna, and also allows for saving of TIFF. 
* `sparse_point_io.py` is a module that loads sparse points, such as locations of cell bodies. It reads a variety of file types such as MaSIV, VV, and Lasagna PTS files.
* `line_reader_plugin.py` is similar to sparse points, but points are associated with lines.
* `tree_reader_plugin.py` is another class (similar to the line reader) that reads in tree data, such as traced axons. 
* `LSM_reader_plugin.py` Reads LSM files but hasn't been well tested. 

## Ingredients
The ingredients are classes which live in `/lasagna/lasagna/ingredients` and inherit 
 [lasagna_ingredient.py](https://github.com/SainsburyWellcomeCentre/lasagna/blob/master/lasagna/ingredients/lasagna_ingredient.py).
The "ingredients" are the elements which are added to plot axes. 
Ingredients include things such as:
 - [imagestack](https://github.com/SainsburyWellcomeCentre/lasagna/blob/master/lasagna/ingredients/imagestack.py) handles display of stacks
  - [sparsepoints](https://github.com/SainsburyWellcomeCentre/lasagna/blob/master/lasagna/ingredients/sparsepoints.py) handles display of point clouds associated with things like soma locations.
  - [lines](https://github.com/SainsburyWellcomeCentre/lasagna/blob/master/lasagna/ingredients/lines.py) handles display of line data, including things like traced neurite trees. 

## Plugins
Plugins live in `lasagna/lasagna/plugins`. 
They inherit [lasagna_plugin](https://github.com/SainsburyWellcomeCentre/lasagna/blob/master/lasagna/plugins/lasagna_plugin.py).
