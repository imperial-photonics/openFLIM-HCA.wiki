[OpenHCA-FLIM &#x03BC;Manager Plugin: ](https://github.com/imperial-photonics/OpenFLIM-HCA/wiki/0-Home) [Software reference: ](https://github.com/imperial-photonics/OpenFLIM-HCA/wiki/1-Software-reference) Getting started

### Installation

First, download and install &#x03BC;Manager [here](https://www.micro-manager.org/wiki/Download%20Micro-Manager_Latest%20Release). 

>**NOTE:** certain devices (crucially, Artemis cameras) will only work with the 32-bit version! 

Next, copy **FLIMPlateReaderGUI.jar** into the _mmplugins_ folder in the &#x03BC;Manager installation. 

The OpenHCAFLIM folder contains plate definition (.xplt) files; this folder should be copied to the _mmplugins_ folder too. *FROM WHERE?*

Finally, in order that FLIM files can be saved according to the OME.tiff standard - that is, with lifetime encoded along the ModuloAlongT - it is necessary to unpack the the latest [bioformats_package.jar](http://downloads.openmicroscopy.org/bio-formats/5.0.6/artifacts/bioformats_package.jar) to the _plugins\Micro-Manager_ folder in the &#x03BC;Manager installation. It is currently also necessary to include the [POI](http://www.apache.org/dyn/closer.cgi/poi/release/bin/poi-bin-3.10.1-20140818.zip) jar in this folder, for handling import/export to .xlsx files. 

_Something about device adapters not yet included in MM distribution_

### Setup

_Something about config files_

_Something about calibration files?_

### Running the OpenHCA-FLIM &#x03BC;Manager plugin

From the main &#x03BC;Manager window, choose Plugins - OpenHCA-FLIM Plugin. 

The OpenHCA-FLIM plugin window should now appear. 