# Devise a way to organize the source tree

_Assets_

In this map all of the images/models and other content will be placed.
These are also all divided in their respective subfolders.


_Docs_

All the general documents will be placed in this map. Except for the general ReadMe. Which will be placed in the root folder of the master branch.


_Include_

All the header files included in the Irrlicht Engine are placed here. Every developer should configure a reference to this map in Visual Studio 2010.


_Lib_

The Irrlicht .lib and Irrlicht.dll files will be placed in this map. Every developer should configure a reference to this map in Visual Studio 2010.


_Lib Sources_

The source code of the libraries.


_Source_

All the source files (i.e. Game Engine and Stations) are placed in this folder. These different source files are also divided in their own subfolders. Also in this branch there will be a Project File (PSI) 


_Tools_

All external dependencies of tools will be placed in this map. 


##What will be separate libraries? 

Only the third party libraries will be separate libraries.  Like the Irrlight library, libraries like a sound library could be included. The source code written by the developers will remain source code inside the project. So changes can easily be made to these elements. 


##Will 3rd party libraries be linked as a binary or as source code?

Third party libraries will be linked as a binary, since we don’t want to give developers the opportunity to make (accidental) changes to these files. If libraries contain code which we want to alter due to circumstantial implementation, we can change the source project and re-build the library.
NOTE: Always make sure the libraries are free to use, by reading the license of that library.

