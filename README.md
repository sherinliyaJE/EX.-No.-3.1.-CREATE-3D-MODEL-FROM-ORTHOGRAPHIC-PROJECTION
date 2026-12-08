# EX. No.3.1. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE:

## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
Open Fusion 360, start a new design, and save it as "Ex 1.2 Fork".
Head profile: Click Create Sketch on the front plane.
<img width="533" height="826" alt="Screenshot 2026-11-30 214305" src="https://github.com/user-attachments/assets/e923d4b4-a2d2-4432-971a-aff6dd3261d2" />

Draw the pin hole center at the origin.
Draw an R16 circle there for the rounded left end
<img width="680" height="602" alt="Screenshot 2026-11-30 215005" src="https://github.com/user-attachments/assets/449240cd-3fdd-4491-8054-0ac8faa95c0f" />
.
Draw a horizontal line from the top of the circle to a point 36 to the right, then down 32 to the bottom of the circle, then back left. Trim the right half of the circle away.
Draw a Ø16 circle at the origin for the pin hole.

Dimension everything with Sketch Dimension (D) and Finish Sketch.
Extrude the outer profile (not the hole) by 40, using Symmetric so it's centered. This is the head block.
Extrude the Ø16 circle as a Cut through all, so the hole passes through the full width.
Slot: Make a sketch on the top face of the head.
<img width="615" height="520" alt="image" src="https://github.com/user-attachments/assets/8bfbf2b9-0588-468c-8dd1-27c30563987d" />

Draw a rectangle 18 wide, centered on the middle, running from the left end for 41.
Finish Sketch and extrude it as a Cut through all, so it goes the full 32 height.
Shaft: Make a sketch on the right face of the head.
Draw a Ø18 circle at the center of the face.
Finish Sketch and extrude it by 32 as a Join.
Use Inspect > Measure to check 52, 40, 32, 36, 11, 18, Ø16, Ø18 and R16 against the drawing.
Drawing: Go to File > New Drawing > From Design
<img width="311" height="342" alt="Screenshot 2026-12-08 063221" src="https://github.com/user-attachments/assets/295ddb6c-a117-4aa8-aa67-924b119bf9e3" />
.
Choose the ISO standard, an A3 or A4 sheet, and scale 1:1.
Place the front view first, then project the top view above it and the right view to the side.
Use Dimension to add all the sizes shown above, and add the center lines for the pin hole and the shaft.
Export the drawing as a PDF
7.	
## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198551872-276f8b80-bea8-4d4a-b2e8-bfdcd1e9d3cc.png)

## OUTPUT:
<img width="1920" height="1080" alt="Screenshot (45)" src="https://github.com/user-attachments/assets/a767e6fa-3b56-4846-ba04-4bbf2efae939" />

## RESULT:
Thus, 3D model is created from orthographic projection.
