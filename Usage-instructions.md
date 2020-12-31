Welcome to the Ortur-postprocessor-for-Fusion360 wiki!
Process for it to be used:
1) Make any design you want to cut/etch in fusion360.
2) Go to manufacture and under setup, make new setup.
3) Under Your setup, select a Machine: Autodesk Generic Cutting Machine (Use filters in the right, check cutting or place the name in search) and select it.
4) Press edit your Machine and fill:
Description: Ortur 
Model: Master 2
Vendor: Ortur 
CNC Control: GRBL
Dimensions: 
Width: 400 mm
Height: 1 mm
Depth: 430 mm
Weight: 1 kg
Capabilities: Cutting
Motion: 
Maximum feedrate: 9000 mm/min
Maximum block processing speed: 1000
Work piece:
Maximum Workpiece X: 400 mm
Maximum Workpiece Y: 430 mm
Maximum Workpiece Z: 55 mm
Weight Capacity : 100 kg
Machining Time:
Feedrate Ratio (%) 100
Total Change Time: 15 s
Post processing: 
Number of work offsets: 100
Post Location: (browse where you stored the file *.cps)
Post processor: ortur_grbl.cps
Post Output Folder: (Set the folder you want your post-processed gcode files) 
Set it in your units, Millimeters and Save (For you not to fill these again)
Press ok
5) Setup, select cutting.
Select your prefered Work coordinates
6) Under Model, select the models you want to edge or cut
7) Go to the stock Tab, 
Select your prefered stock
8) Go to Post Process
Program Name: Set the name of your Gcode file. And comments (will appear inside your file)
Press ok

9) Under Cutting select 2D profile
10) Select the tool you just configured
11) Select Your Preset - Vaporize (to cut) -Etch or through auto (Power is set in the settings after)
12) Select your feedrates ->For your material
13) Go to Geometry tab and Select the contours you want to do, add tabs if you need them
14) Go to heights tab, Set all heights to 0 mm (Ortur  will make an error unless you change the Z axis height in the grbl config, it is set to 1mm by default )
15) Go to Passes tab and set Sideways compensation to center, for it to trace the laser where your lines are.
16) Go to Linking Tab, in Leads and change Lead-In Sweep angle to 90 deg

Press ok

In actions Menu you can simulate your etching/cutting.
You can add as many layers in different Presets (see 11) 
To generate the gcode select one or several of your profiles, or the complete setup folder for all, and then select under the actions tab press the post process.

Set the Property values and Power levels:
for the ortur Full power is S1000 or 100%
equivalently 5% power would be S50
You can set the power you want for the presets you selected here.
Press post and you will generate your Gcode.
Open with your preferred streaming gcode program.
Enjoy :)
