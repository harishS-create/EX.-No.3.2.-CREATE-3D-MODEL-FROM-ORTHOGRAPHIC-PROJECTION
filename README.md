# EX No.3.2. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE:07/12/2026
## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
Step 1: Launch Fusion 360 and Create a New Design
1. Switch on the computer and open Autodesk Fusion 360. Wait until the application has loaded completely and sign in if
required.
2. From the File menu, select New Design to open a blank design workspace.
3. Check that the Design workspace is active and select the Solid tab from the toolbar.
4. Look at the Browser panel on the left. It contains the document settings, origin, sketches, bodies and construction features.
5. Press Ctrl + S, enter the file name EX_3_2_Pipe_Strap, choose the required project folder and save the design.

Step 2: Set Units and Study the Orthographic Drawing
1. Expand Document Settings in the Browser panel and click the units option.
2. Choose Change Active Units, select Millimeter (mm) and click OK.
3. Study the supplied top, front and right-side views. Identify the base outline, raised curved portion, central rectangular opening
and the three circular holes.
4. Note the dimensions marked in the drawing: 420 mm overall length, 300 mm central length, 150 mm width, 150 mm centre
reference, 30 mm base thickness, 110 mm overall height and 60 mm opening height.
5. Also note the circular details: two end holes of Ø40 mm, one central hole of Ø20 mm, end radius R60 mm and raised arch
radius R110 mm.
6. Keep the same orientation while sketching. Use the aligned views together to understand where each feature belongs, and do
not assign an unlabelled dimension without checking the other views.

Step 3: Sketch the Base Plate Profile
1. Click Create Sketch and select the horizontal XY Plane.
2. Use the line, rectangle and arc tools to draw the base plan profile according to the top view. Create the central rectangular
region and the rounded end portions.
3. Use Sketch Dimension by pressing D to enter the specified overall length of 420 mm and width of 150 mm, and locate the
central portion using the 300 mm dimension.
4. Use the R60 mm dimension to define the rounded end geometry as indicated in the drawing.
5. Apply horizontal, vertical, tangent, coincident and symmetry constraints wherever appropriate so that the outline is accurate
and closed.
6. Click Finish Sketch after checking the profile and dimensions.

Step 4: Extrude the Base Plate
1. Press E or choose Create > Extrude from the Solid toolbar.
2. Select the closed base plate profile.
3. Enter 30 mm for the extrusion distance, matching the base thickness shown in the front view.
Page 1
EX. No. 3.2 – 3D Solid Model of a Pipe Strap
4. Set the operation to New Body if this is the first solid feature.
5. Check the preview to ensure that the base is extruded perpendicular to the sketch plane, then click OK.

Step 5: Sketch the Raised Curved Support
1. Select a vertical side plane through the middle of the base, or create a sketch on a suitable side face where the front elevation
can be drawn accurately.
2. Start a new sketch and use the projected edges of the base as references where necessary.
3. Draw the raised curved profile shown in the front view. Use an arc with radius R110 mm and connect it smoothly to the
horizontal portions of the base.
4. Use the drawing's 110 mm overall height and the aligned front and right views to position the top of the curved support.
5. Use construction lines and dimensions to centre the arch across the component, then close the profile against the base as
required.
6. Click Finish Sketch.

Step 6: Extrude the Raised Support Across the Width
1. Press E and select the closed raised-support profile.
2. Set the extrusion direction across the width of the base and enter the width required by the right-side view, 150 mm.
3. Choose Join so the raised support becomes part of the base plate.
4. If the support is intended to be centred, use the Symmetric direction option and set the measurement to the whole length.
5. Preview the feature from the top and isometric views to confirm that it is centred and joined correctly, then click OK.

Step 7: Create the Central Rectangular Opening
1. Select the front face of the raised support and click Create Sketch.
2. Use the rectangle tool to draw the central opening shown in the front view.
3. Set the opening width to 120 mm and position it symmetrically about the vertical centreline.
4. Use the 60 mm dimension from the right-side view to set the opening height/level as indicated by the drawing.
5. Finish the sketch, press E, select the opening profile and set the operation to Cut.
6. Use Through All or the appropriate cut extent so the opening passes through the raised support, then click OK.

Step 8: Create the Two End Holes
1. Select the top face of the base plate and start a new sketch.
2. Use Create > Circle > Center Diameter Circle to draw one circle on each rounded end.
3. Set both circle diameters to 40 mm and position their centres on the longitudinal centreline, as shown in the top view.
4. Use the 300 mm and overall 420 mm dimensions as references to position the end-hole centres accurately.
5. Finish the sketch, press E, select both circular profiles and choose Cut.
6. Set the cut extent to Through All and click OK to form both end holes.

Step 9: Create the Central Ø20 mm Hole
1. Create another sketch on the top face or on the appropriate horizontal face indicated by the top view.
2. Select the centre point of the component using the origin, centreline or projected construction geometry.
3. Draw a centre-diameter circle and enter 20 mm for its diameter.
4. Finish the sketch and use Extrude with the Cut operation.
5. Set the extent to pass through the required material and confirm the cut.

Step 10: Check the Raised Support and Side Profile
1. Rotate the model to the right-side view and compare its profile with the supplied right view.
2. Check the overall height of 110 mm, the width of 150 mm and the opening level marked 60 mm.
3. Confirm that the arch follows the R110 mm profile and that the base thickness is 30 mm.
4. If any sketch needs correction, edit the relevant sketch dimension or feature rather than creating an overlapping extra solid.
Page 2
5. Use Inspect > Measure to verify the labelled dimensions.

Step 11: Final Inspection and Save the Model
1. Click the Home view or use the ViewCube to display the completed model in an isometric view.
2. Compare the model with the top, front and right-side orthographic views and check the base, curved support, rectangular
opening and all three holes.
3. Verify the 420 mm overall length, 300 mm central length, 150 mm width, 30 mm base thickness, 110 mm height, 120 mm
opening width, Ø40 mm end holes and Ø20 mm centre hole.
4. Press Ctrl + S to save the completed Fusion 360 design

## INPUT:
<img width="842" height="572" alt="Screenshot 2026-12-07 203359" src="https://github.com/user-attachments/assets/5df29ced-1d3c-4b1b-92fb-4a0d2239a55f" />


## OUTPUT:
<img width="2482" height="1755" alt="image" src="https://github.com/user-attachments/assets/d4440c20-f178-4c1e-9bed-a22488bfcb82" />

## RESULT:
Thus, 3D model is created from orthographic projection.



