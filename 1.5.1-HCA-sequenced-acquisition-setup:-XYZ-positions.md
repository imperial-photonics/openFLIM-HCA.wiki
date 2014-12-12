[OpenFLIM-HCA &#x03BC;Manager Plugin: ](https://github.com/dougkelly88/uManagerPlugins/wiki/0-Home) [Software reference: ](https://github.com/dougkelly88/uManagerPlugins/wiki/1-Software-reference) [The sequenced acquisition panel: ](https://github.com/dougkelly88/uManagerPlugins/wiki/1.5-The-sequenced-acquisition-panel) XYZ positions. 

In this tab, a parameters allowing automated acquisition across XYZ positions are set up. 

## Prefind panel

![Prefind](https://github.com/dougkelly88/uManagerPlugins/blob/master/FLIMPlateReaderGUI/wiki%20files/PrefindControls.png)

Configure and run an scan of XY positions in the plate in order that fields of view of interest can be automatically identified and added to the sequence of fields for subsequent FLIM imaging. 

### Intensity threshold value

Regions with intensity greater than this value (with current acquisition settings) are considered to be objects of interest. 

### Desired number of FOV/well

The target number of fields of view desired for subsequent HCA-FLIM acquisition. 

### Attempts before failing

If this number of fields of view are interrogated consecutively without any fields of interest being identified, the prefind algorithm moves to the next well. 

### Quick prefind

Perform prefind based on the settings entered above. 

### Setup advanced prefind

Open dialog to allow more advanced prefind algorithms to be employed. 

## Stored XYZ positions

![FOVtable](https://github.com/dougkelly88/uManagerPlugins/blob/Check-Wiki/FLIMPlateReaderGUI/wiki%20files/Fred_HCA_sequencing_Stored_xyz_positions.png)

A table showing the XYZ positions currently stored for use in HCA-FLIM sequenced acquisitions. Fields can be manually added or deleted using the context menu associated with the table; double-clicking X, Y, or Z-position columns allows manual editing of individual values. 

### Z as offset/absolute Z

When the HCA-FLIM sequence is started, the Z positions may be considered as offsets with reference to the autofocus position (or the starting position, if no AF is available). Alternatively, absolute Z values can be used regardless of AF position. 

### Generate Z stack...

![GenerateZStack](https://github.com/dougkelly88/uManagerPlugins/blob/master/FLIMPlateReaderGUI/wiki%20files/ZStackControls.png)

The first and last positions of a Z stack and the size of steps between Z positions are set here. 

### Clear Z stack

Removes the current Z stack.

### Store current XYZ

The current stage/objective position is saved to the table of fields of view for use in the HCA-FLIM sequenced acquisition. 

### Clear stored XYZ

Removes all current fields from the table. 

## Plate map

![Platemap](https://github.com/dougkelly88/uManagerPlugins/blob/Check-Wiki/FLIMPlateReaderGUI/wiki%20files/Fred_PlatemapControls.png)

This panel shows a map of wells in the plate based on XPLT plate properties files that can be loaded using **File - Load plate properties...**, highlighting wells in which there are fields of view saved for the current HCA-FLIM sequenced acquisition. 

### Auto-generate FOVs? 

When this check box is toggled to TRUE, selecting wells (by drawing a box on the plate map) results in the XYZ position table being populated automatically. 

### \# FOVs

Determines the number of fields automatically generated per well. 

### Spiral/Ring

Determines whether fields are generated sprialling out from the centre of the well, or in a ring at a given distance from well centre. 

### Ring radius (&#x03BC;m)

Determines the radius of the ring of automatically generated fields. 
