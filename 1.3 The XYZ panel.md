[OpenFLIM-HCA &#x03BC;Manager Plugin: ](https://github.com/dougkelly88/uManagerPlugins/wiki/0-Home) [Software reference: ](https://github.com/dougkelly88/uManagerPlugins/wiki/1-Software-reference) The XYZ panel

In this tab, all controls relating to XY (stage) and Z (objective) motion are found. 

## XY controls

![XYControls](https://github.com/dougkelly88/uManagerPlugins/blob/master/FLIMPlateReaderGUI/wiki%20files/XYControls.png)

### Go to well

When Go button is clicked, the stage moves such that the FOV is in the centre of the selected well. 

### Pan tools

Pan the stage left, right, up or down. The magnitude of the step is defined by the **Step size (&#x03BC;m)** field; single arrows pan the stage by the distance defined in this field, whilst double arrows pan the stage by twice that distance. 

### Well map

Displays position of the current field of view (red rectangle) relative to the current well (cyan circle/square). In addition, the positions of saved fields of view in this well are shown (green rectangles). 

## Z controls

![ZControls](https://github.com/dougkelly88/uManagerPlugins/blob/master/FLIMPlateReaderGUI/wiki%20files/ZControls.png)

### Z focus

Adjust the focus position towards or away from the sample by a step the magnitude of which is determined by the value entered in **Step size (&#x03BC;m)**. 

### Autofocus

Set up autofocus such that the objective defined in the drop-down list **Autofocus objective** is used, noting that this need not necessarily be the same as the imaging objective and in fact _must be different_ when using the Olympus ZDC autofocus with low magnification/NA objectives. 

The position assumed by the objective at the end of the autofocus routine will be that determined by the hardware autofocus plus the fixed value defined in **AF offset (&#x03BC;m)**. 

## Manual controls

Toggles for varying degrees of manual control. 

![HRIControls](https://github.com/dougkelly88/uManagerPlugins/blob/master/FLIMPlateReaderGUI/wiki%20files/ManualXYZControls.png)

### Return microscope controls to chassis?

Enables all chassis buttons on the IX81 frame. 

### Return stage control to joystick

Enables manual control of stage position. _TODO: check stage position following return of control such that current FOV/well position can be appropriately set._

### Return focus control only?

Enables the focus adjustment on the microscope frame without enabling any other chassis control buttons. 

### Keyboard stage control

_TODO: allow control of the stage using keyboard arrow keys to simulate joystick control; useful for acquisitions over remote desktop._