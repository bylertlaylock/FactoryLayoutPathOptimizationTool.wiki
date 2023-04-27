Welcome to the FactoryLayoutPathOptimizationTool wiki!

INTRODUCTION

Welcome to the Factory Layout Path Optimization Tool. Whether for a factory, a warehouse, or another building with AutoCAD files of the layout available, this tool is here to help you calculate shortest path between any two points in the building. 

PURPOSE OF THE TOOL

The Factory Layout Path Optimization Tool aims to assist facility managers, industrial engineers, emergency responders, architects, building occupants, and others in finding the most efficient route based on distance within a building. It is useful in many use cases including large factories, commercial spaces, educational institutes, and other facilities where optimal navigation may be challenging due to the complexity of the building layout. 

KEY FEATURES

•	Import floor plans in AutoCAD
•	Processing and flattening of paths into graph representations for precise calculations
•	Selection of start point, end point, and any number of stairwells or other material move points within a layout
•	Visualization of the shortest path in an interactive 3D plot

SYSTEM REQUIREMENTS

In order to use the tool, your computer must meet the following requirements: 
•	Operation System: Windows 10, MacOS 10.15 or later. It may work on older system specifications as well. 
•	 Memory: at least 4 GB of ram recommended 
•	Storage: at least 100MB of storage required 
•	Display: 1024x768 or higher resolution monitor or laptop resolution recommended
•	Peripherals: mouse required

GETTING STARTED

This section will guide you through the process of installing, launching, and setting up properly to successfully use the tool. Following these steps will ensure you have a smooth experience using the tool. 

INSTALLATION AND SETUP (MACOS)

1.	For the purpose of this Senior Project User Manual, you can find the final builds located on the [Dropbox folder](https://olemiss.app.box.com/folder/205151182544). If you are on macOS, you can simply run the executable file. 
 
Figure 1: DropBox Final Builds
2.	After downloading the compressed (.zip) file for your respective system, double click or extract the folder to find the executable file. 
3.	Once you have downloaded the tool onto your desktop, you are ready to launch the tool. 
NOTE: This is a Python script packaged into a standalone macOS application (Unix Executable file) using Pyinstaller. This bundles the Python interpreter and all required dependencies and assets within the app. This means that you do not have to install Python, pip, or any additional dependencies on your system to use the application. Please see the next instructions for using on Windows system. 
LAUNCHING THE TOOL (MACOS)
1.	You can navigate to the folder that you downloaded the application to, or you can search for “FactoryLayoutPathOptimizationTool.exe” on your system. 

NOTE: If you are on MacOS, and double click the application, you will not be able to execute the application because of security reasons. To bypass the security message, simply right click or control click the file and press “Open” and “Open” again to continue to execute the application. 

2.	Upon launching the application, the main window will appear, presenting you with the user interface and various options to import and process the data. 

INSTALLATION, SETUP, AND LAUNCH (WINDOWS) 

For Windows, installation and setup looks different than on macOS. Windows users will have to run the application through the terminal. First, download the compressed folder located in the Dropbox. It contains images and the Python script you will execute. 
Your system will need to have Python installed as well as all of the dependencies needed in order to run the application. 
1.	First, download Python. Ensure that the path variable contains your Python. 
a.	https://www.python.org/downloads/
2.	Install pip 
a.	https://pip.pypa.io/en/stable/installation/
3.	Follow the instructions to ensure you have Python and Pip successfully installed. 
4.	Navigate to the folder that contains the “factorylayoutpathoptimizationtool.py”. 
5.	Run the file in the command line by using the command “python factorylayoutpathoptimizationtool.py” 
6.	If you run into errors, such as “module Example not installed” 
a.	Install module Example as follows: 
i.	Pip install Example 
3.	After you resolve any issues, run it again and it should launch the tool. Upon launching the application, the main window will appear, presenting you with the user interface and various options to import and process the data. 


AUTOCAD FILE SETUP 
 
Figure 2: AutoCAD with Added Path
1.	In order to use the tool, you must have AutoCAD files of the file type (.dxf). 
 
Figure 3: .dxf File Type Required
2.	In order for the graph to be rendered properly, you must have the path displayed with the following requirements: 
a.	All walkable areas, or areas you would like to consider part of the shortest path calculation should be labeled with a line or polyline. 

b.	The lines or polylines should be the color Cyan 


c.	The lines or polylines should exist on Layer 0 within your AutoCAD file. 
 
Figure 7: Layer 0 located in Properties
USER INTERFACE OVERVIEW
The Factory Layout Path Optimization Tool offers a user-friendly interface designed to help you navigate the tools basic functionality without breaking the tool in any way while interacting with it. 
WELCOME
The welcome page is the first page you will see when executing the application. It has a basic synopsis of the requirements to use the tool. After pressing “Get Started!”, you will be prompted with the number of layouts in your building. 
MAIN WINDOW
The main window is the central window that you will interact with the tool. It begins after you have entered the number of layouts in your building. It holds the tabs and the various buttons available necessary to use the tool. 
TABS
 
Figure 8: Tabs Overview
Each tab represents the Floor that is selected. Each floor will hold its individual layout and stairwells, and/or start and end point if applicable. 
BUTTONS
There are several buttons to work when with using the tool: 
1.	Browse for Layout
a.	This is the first button that you need to press when navigating each tab. You will use this button to open the file navigation browser to select the respective layout for this floor. 
2.	Toggle Set Stairwells (Press Again When Done) 
a.	By pressing this button, you can select the stairwells or other material move points that need to be considered on a layout. If a stairwell or material move point is not exactly on the path, no worries! Simple press on the layout around where it is and the tool will find the closest point for the stairwell to be on the layout. 
b.	After you are finished selecting the stairwells, press the button again to toggle it off. 
3.	Toggle Set Start Point (Press Again When Done) 
a.	By pressing this button, you will select the start point across all the floors. This start point is the only start point that can be pressed on any floor. 
b.	After you are finished selecting the start point, click the button again to toggle it off. 
4.	Toggle Set End Point (Press Again When Done) 
a.	By pressing this button, you will select the end point across all the floors. This start point is the only start point that can be pressed on any floor. 
b.	After you are finished selecting the end point, click the button again to toggle it off. 
5.	Calculate Shortest Path 
a.	The Calculate Shortest Path button is only available until each tab’s layout, at least one stairwell has been added on each floor except for the last floor, and a start and end point have been selected. 
PLOT TAB
The plot tab is empty until the Calculate Shortest Path button has been pressed. This tab holds the 3D rendering of the building’s paths and the shortest path as calculated by the user input. 

UPLOADING INFORMATION 
UPLOADING LAYOUTS
As seen in the figure below, select the “Browse the layout” button in order to prompt the file dialog box. Then, navigate to your respective .dxf file for this floor. 
 
Figure 9: Browse for the Layout Button
After you press Browse for the layout, you will need to navigate to the .dxf file you are uploading and press “open” as seen below. 
 
Figure 10: Open Layout
Now that you have opened your layout into the respective floor’s tab, you will see it rendered with the path in the color Cyan. If you do not see your file rendered in the window, or lines missing, ensure the following: 
•	Path is created with line or polyline entity
•	Line or polyline are color Cyan
•	Line or polyline exist in layer 0 
•	Line or polyline are all connected to each other 
 
Figure 11: Layout Rendering
Repeat this process for all of the floors that you will be uploading by navigating to their tab and uploading the respective file for that floor. 
 
Figure 12: Additional Floors
SELECTING STAIRWELLS/MATERIAL MOVE POINTS
It is now time to add where each stairwell or material move point you would like to consider when traveling to the subsequent floor. To do this, toggle the “Toggle Set Stairwells” button as seen below. You can place as many stairwells as you would like. The tool will find the closest applicable vertex for the particular stairwell you would like to place. 
Also, our tool does not assume that if you have a stairwell that connects floor 1 to floor 2, that there is also a stairwell at the same location from floor 2 to floor 3. If this is the case, please add both the stairwell at the same point on floor 1 and floor 2. The stairwells that you will list on each floor is only considered when traversing from that floor to the next floor. For example, if a stairwell ends on floor 2, given that it connected floor 1 and floor 2, do not list it on floor 2, only floor 1. 

If a stairwell does not exist on the vertex, you can edit your uploaded path to ensure that a vertex is on the point by making the polyline have a vertex where the stairwell is located. You can have as many vertexes in your path as you would like dependent on how you create your path prior to uploading into our tool. 

 
Figure 13: Stairwell Placement
After you have finished selecting the stairwells, press the button again. Do this for every floor’s layout, except for the last floor. There is no need to go up! 

SELECTING STARTING POINT AND END POINT
 
Figure 14: Start Point
In the same way that you selected the stairwells, we will select the start and end point. 
Note: It is important to select the start point prior to selecting the end point, and that the start point be on a lower floor than the end point. 
There can only be one start point and one end point across all of the floors. The calculate shortest path button will not become available until the start point, end point, and respective stairwells have been set. 


 
Figure 15: End Point
Now, select the end point as seen above on wherever you would like to end. Now, the Calculate Shortest Path button is available since all of the requirements have been met. 
GENERATING SHORTEST PATH
To generate the shortest path and visualization, be sure to have a layout added to each floor, each floor has stairwells listed except for the last floor, and a start point and end point selected. Now, you can press the Calculate Shortest Path button at the top right. 
 
Figure 16: Shortest Path Button
After you press the button, navigate to the Plot tab. The Plot tab has the visualization for the floors, their original paths, and then the calculated shortest path. You can pan and rotate in the visualization (Pan by using the top roller wheel on your mouse, or rotate by using your left click on mouse. 

 
Figure 17: Plot Tab and Shortest Path Visualization
CONTACT AND SUPPORT INFORMATION
If you have any questions about the tool, potential improvements, or implementation questions, feel free to reach out to the creator of the tool. 
Tyler Blaylock 
Email: [tylerblay01@gmail.com](mailto:tylerblay01@gmail.com)