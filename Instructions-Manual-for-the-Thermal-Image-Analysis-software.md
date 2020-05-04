## General instructions and notes:
***
* The software runs as a Command Line Interface. The options are displayed on the command line, and the user input is entered either in the terminal itself or on the image (whenever an image is present)
* All the image interactions are with OpenCV which makes use of the QT backend. When an image is present, and options are displayed on the command line, change the main window to the image window and press the option number key on the keyboard followed by the `Enter` key. 
_Note: In some cases, you might have to Alt+Tab to the image window. (Will fix this later if I can)_
* When no image window pops up, you'll have to enter the input in the terminal followed by `Enter`
* The initial image displayed at the beginning is **NOT** the raw image.  It is the image with the values scaled wrt a line parallel to the Y-Axis through centre of the image. To invert the  scale of the image between the raw, and this default scaled image, use the _Invert Image Scale_ option.
  
***

## Program Flow: 
* Press `Enter` to move through stages
1. Tools/Features options displayed on the terminal with an _'Enter Input'_ image window where you choose the appropriate option on the image window.
2. Depending on the option chosen, another image window pops up where you draw (contour,rectangle,line,etc..)  or enter in the command line.
3. A _'Main Window'_ where all interactions happen.
Continuously loops between the above three until the user wishes to exit which he can do so by choosing the _'Exit'_ option in the _Enter Input_ stage.

***

## Notes on drawing contours, and other figures:
For _ROI Scaling_, _Draw Areas_, _Draw Lines_, and _Draw Spots_, the user will have to draw the figures as appropriate. The following notes are for the different figures and their behaviour in the _Main Window_.
1. **ROI Scaling**: If _ROI Scaling_ is chosen, it opens a window names as _Image_ where the user will have to draw the are with respect to which the entire image is scaled.  
    * To draw the area: Click the left mouse button on the starting point in the image **and hold**--> Draw the required shape --> Release the left mouse button --> Press the `Enter` key.  
       _Note: The figure will close itself even if the drawn shape is not closed_
2. **Draw Areas**: If this option is chosen, it prompts another on input from the user on whether the measurement area required is a free hand area, or a rectangle. **This must be entered on the command line itself**. Press `Enter` after choosing the option, and it opens up the _Image_ window. _Multiple areas can be drawn, but **not** simultaneously. They will have to be drawn in multiple iterations by choosing the option. This will be changed in the future._
    * If _Freehand_ option was chosen, proceed like drawing the shape following instructions from **ROI Scaling**  
    * For Rectangle: Left click on the image where the **TOP LEFT** of the rectangle would be, and hold --> Drag to the **BOTTOM RIGHT** of the rectangle --> Release --> `Enter`.
3. **Draw Lines**: On choosing the option, the _Image_ window pops up where the line can be drawn to obtain a _Temperature vs Distance along the line_ plot. This line cannot be moved unlike the others, and immediately produces the plot once `Enter` is pressed.
    * Left click on point1 of the intended line --> Release --> Left click on point2 -->  `Enter`.  
      _Note: The line is not displayed while drawing_
4. **Draw Spots**: The _Image_ window opens where spots can be placed on the image.  
    * Multiple spots of fixed radius can be placed on the image by Left Clicking on the image. For each click, a spot will be placed centred on the point --> Press `Enter` when done. 


***
## Main Window behaviour, and user interactions:
 * All areas (Roi Scaling, Draw areas, Spots) can be moved from their originally drawn positions. For ROI Scaling, the image is scaled dynamically as the area is moved. To move:  
   Right Click inside the area --> Hold and drag --> Release  
    _Note: Corner Behavior: If the shape is tried to move beyond the edges, it throws warnings_
 * To get the area information (Draw Areas, spots) double click (Left button) inside the area. The information is displayed on the terminal.
 