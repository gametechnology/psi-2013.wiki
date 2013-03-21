#Setting up a Visual Studio 2010 project. 
This is a tutorial on how to set up a project in Visual Studio 2010 and make it compatible with the folder structure of the master branch of the PSI project. It is a prerequisite that you clone the master branch!


Note: This document will be revised during the 2nd sprint - if you have any additions or there are things that aren't clear, please contact team 6!

##CREATING THE SOLUTION. 
 
To keep the locations of all solution and project files clear, we will store them in the ‘build’ folder with their corresponding sub-folder. Choose ‘Visual C++ -> Empty Project’ for making a project and be sure to have the box with “Create directory for solution” unchecked. Make up a name for your project and click ‘OK’. 
  
Note: If you want to use only one project in your solution then skip the following and go to step 3. 

The solution will have a project attached to it with the same name as your Solution. Our recommendation is that you delete the project by right clicking on it and select ‘remove’. Go into the ‘build’ folder and delete the vcxproj files. 
 
[Screenshot 1](https://docs.google.com/file/d/0B3Jwg7s7fix-YmtxN0RQTjNzRjg/edit?usp=sharing)
 
##ADDING A NEW PROJECT TO YOUR SOLUTION. 

Right click on the solution in your solution explorer and select ‘Add -> New project’. In the screen select ‘Visual C++ -> General -> Empty Project’ and make up a name. Click ‘Browse…’, navigate to the ‘build’ folder and into the corresponding sub-folder of your solution. Create a new folder inside the sub-folder with the same name as your project. Select the folder and submit. Then click ‘OK’ to create your project. 

[Screenshot 2](https://docs.google.com/file/d/0B3Jwg7s7fix-TkNaQzFSZ25FZzA/edit?usp=sharing)

If you did everything right your folder structure will be like this: 
•	Root folder to build 
 	ExampleSolution (Containting the solution file) 
•	ExampleProject (Containing the vcxproj file) 
 	 
##ADDING SOURCE FILES TO THE PROJECT. 
All the source files from your project will be saved in the corresponding folder in the ‘source’ folder. So for the example the ‘source’ folder will contain ‘ExampleProject’ (note: use the project name and NOT the solution name). In the solution browser: right click on the project and go to ‘Add -> New Item…’. Select C++ File (.cpp) and browse to the corresponding folder in ‘source’ by using ‘Browse…’. Make up a name and save the file. Always place your files in the corresponding ‘source’ folder! You can – of course – make your own sub-folders in the corresponding folder in ‘source’. 

[Screenshot 3](https://docs.google.com/file/d/0B3Jwg7s7fix-Q21FV2ZIR09lcDA/edit?usp=sharing)
	 
##C++ AND LINKER OPTIONS OF THE PROJECT. 
All the include files for your project will be stored in the ‘include’ folder, the library files are stored in the ‘lib’ folder, the executable of your code will be stored and compiled in the ‘bin’ folder and all the debug files are stored inside their corresponding folders in the ‘temp’ folder. The ExampleProject only uses the Irricht engine for illustration. Please see the following screenshots for every option, 

Note: all the paths are relative to the vcxproj files. 

[Screenshot 4](https://docs.google.com/file/d/0B3Jwg7s7fix-WUZEXy14dVFpZmc/edit?usp=sharing)
  
[Screenshot 5](https://docs.google.com/file/d/0B3Jwg7s7fix-VjYzSmxiMTd4ZDA/edit?usp=sharing)
  
[Screenshot 6](https://docs.google.com/file/d/0B3Jwg7s7fix-eUIyaUJmWnotSHM/edit?usp=sharing)  

[Screenshot 7](https://docs.google.com/file/d/0B3Jwg7s7fix-NWRWSGlCYUVMLXM/edit?usp=sharing)

If you did everything right the project will be compatible with the folder structure in the Master branch and WILL be easy to merge. 
 