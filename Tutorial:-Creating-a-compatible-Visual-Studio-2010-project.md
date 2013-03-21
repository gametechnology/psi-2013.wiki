#Setting up a Visual Studio 2010 project. 
##CREATING THE SOLUTION. 
 
To keep the locations of all solution and project files clear, we will store them in the ‘build’ folder with their corresponding sub-folder. Choose ‘Visual C++ -> Empty Project’ for making a project and be sure to have the box with “Create directory for solution” unchecked. Make up a name for your project and click ‘OK’. 
  
If you will use only one project in your solution then skip the following and skip to step 3. 
The solution will have a project attached to it with the same name as your Solution. I would advise you to delete the project by right clicking on it and select ‘remove’. Go into the ‘build’ folder and delete the vcxproj files. 
 
![-](https://lh3.googleusercontent.com/Y9B0SDu6gScahDllmKCtJiIAS4yw7VQ9t684TnhXP5bdwKndc1n-m-_lDQqevhYhSD7eVJn52p8)
 
##ADDING A NEW PROJECT TO YOUR SOLUTION. 

Right click on the solution in your solution browser and select ‘Add -> New project’. In the screen select ‘Visual C++ -> General -> Empty Project’ and make up a name. Click ‘Browse…’, navigate to the ‘build’ folder and into the corresponding sub-folder of your solution. Create a new folder inside the sub-folder bearing the same name as your project. Select the folder and submit. Then click ‘OK’ to create your project. 

![-](https://lh3.googleusercontent.com/C0TQVFLobEjBJXHMAwa-GACP0_S29PgLunBT0jhcaf_6LHK08cA7IAVk8g6VHWyqlzAmfLK6358)  

If you did everything right your folder structure will be like this: 
•	Root folder o build 
 	ExampleSolution (Containting the solution file) 
•	ExampleProject (Containing the vcxproj file) 
 	 
##ADDING SOURCE FILES TO THE PROJECT. 
All the source files from your project will be saved in the corresponding folder in the ‘source’ folder. So for the example the ‘source’ folder would contain ‘ExampleProject’ (note: use the project name and NOT the solution name). In the solution browser: right click on the project and go to ‘Add -> New Item…’. Select C++ File (.cpp) and browse to the corresponding folder in ‘source’ by using ‘Browse…’. Make up a name and save the file. Always place your files in the corresponding ‘source’ folder! You can – of course – make your own sub-folders in the corresponding folder in ‘source’. 

![-](https://lh3.googleusercontent.com/wG_yIkYJmT9mgpQ_WLJUZC0V8Y61BR6Y1GnTN7vFg8LbibKOpQHX2DOV7gEHr8wt-dB40x8_0qM)   
	 
##C++ AND LINKER OPTIONS OF THE PROJECT. 
All the include files for your project will be stores in the ‘include’ folder, the library files are stored in the ‘lib’ folder, the executable of your code will be stored and compiled in the ‘bin’ folder and all the debug files are stored inside their corresponding folders in the ‘temp’ folder. The ExampleProject only uses the Irricht engine for illustration and instead of writing down lots of text down here for every option, I will just show screenshots of all the changes in the options. Note: all the paths are relative to the vcxproj files. 

![-](https://lh3.googleusercontent.com/w5rQ-G_vhZ3gMBVWIoBTnnJDBLFJOPKNxmdy_xqlmeDN6ktW7tTsWpyO6h9VgvIe7gQXzLNGlbE) 
  
![-](https://lh3.googleusercontent.com/N8H1l3gIMQXeTwxzzzBH8B4TUMwuAtUSULaDVaumudkgCw_l9crJhUq4FUBN6dIpoogROAQc1Cw) 
  
![-](https://lh5.googleusercontent.com/_BGK_VxcoOLVgXVN8onJV6k60YZNIVeqgUVAh13cTmd-3IO0l5mArAfoCRYBOp4nkdT0FhLKeyc) 
  
 
If you did everything right the project should be compatible with the folder structure in the Master branch and SHOULD be easy to merge. 
 
Please tell me if you run into any trouble or find some problems with this approach. 