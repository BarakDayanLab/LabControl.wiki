**Editor: Assaf Shonfeld**
## General description of the module
This module controls the mvBlueFOX3-2 camera by Matrix-vision. matrix-vision camera is a digital camera that was purchased at 2019 to exchange the sony analog camera with analog to digital card by NI that was not supported. There are two instances of the camera at the lab that can be used save high quality pictures of NIR radiation. Matrix Vision has Python SDK with variety of functions to control the camera.
## Detailed description
### Software
### hardware
# How to Guide
## Initialization
### hardware
* Our camera has USB3.0 Interface for data streaming. connect a USB cable(support 3.0) from the back of the camera to the computer. The USB supply voltage to the camera.
* **triggering circuit** - A 12-pin video cable should be connected to the trigger input (same as for the analog cameras). 
***

### Software
* Download mvimpact software from matrix vision site
* To use CaptureImage.py mvIMPACT library one must download **C++ 14.0.0** free compiler by microsoft.
* execute C:\Program Files\MATRIX VISION\mvIMPACTAcquire\LanguageBindings\Python\compileWrapperCode.bat
* CaptureImage.py saves and opens the picture from a virtual device (and your real device after you connect it).
How to connect a trigger
A gray video cable should be connected to the trigger input: pictures
The trigger should be connected to the video pin (picture) 
The vd/sync should be terminated to ground.
The power supply should be connected to the power pin - specs


Code structure
The files
CaptureImage.py  - Grab a picture to the memory 
Class - inputs, outputs, description
Functions - inputs, outputs, description
Notes
framesToCapture - has been updated to a parameter for the function instead of manually controlled by CLI (28.11.2020).
self.devMgr = acquire.DeviceManager() - must be deleted at the end of use , if not the access to the camera is denied.
Save image have been added as a function out of captureImage so it would take less time to execute the function.


File b
## Notes
* One can use an actual device or connect to virtual device and develop his code for it. you can choose your device at MvConfig.exe or at devMgr.getDevice("the device name") in MvCamera.py code

General logic (add scheme)

Detailed logic


Important notes

# External links
[Python SDK](https://www.matrix-vision.com/manuals/SDK_PYTHON/) - Functions and explanations
[mvBlueFOX3-2 manual](https://www.matrix-vision.com/USB3-vision-camera-mvbluefox3-2.html)
[Drivers](https://www.matrix-vision.com/USB3-vision-camera-mvbluefox3-2.html)

Bugs/further additions
If capture img is needed to take more than 1 img it would save only the last one. The Img object must have few elements as the size of i
Be aware that each connection of the triggering cable reboots the device, and you’ll need to restart your connection from the software(either python control or wxPropView)
If the wxPropView shows no picture/grid, it means there is a problem with connecting to the camera.
First try to close the window and open it again via the MvDeviceConfigure(x64) software
Try to update firmware - in nvDeviceConfig, right click the camera > update firmware > from local firmware > 
Choose mvBlueFOX3_Update-201216.mvu
If this doesn’t help install the driver again (choose repair in the installation software) and restart the computer. The driver software can be downloaded from Matrix Vision’s site



***
