# Installation

[PlatformIO](https://platformio.org/) is an open source ecosystem for IoT development. You need to install it as a plugin from a supported Integrated Development Environment (IDE). Next sections will describe how to install the PlatformIO plugin from Atom or Visual Studio Code. They are the most popular IDE and are both free to download and great for development. Chose the IDE you prefer.

## Atom
1. Get the Atom IDE from : https://atom.io/
1. Go to the top menu and click **Atom->Preferences->Install**.
1. Search and install package **platformio-ide**.
1. Atom restart might be required before you can continue.
1. Once installed you may have to install some additional packages that will be automatically suggested.
1. Click on the **PlatformIO Home** button (little house icon).
1. Click on **Platforms** Button.
1. Install the **Espressif 32** platform.

That's it! You have everything you need. Read the next sections below.

## Visual Studio Code (Recommended)
1. Get the Visual Studio Code IDE from : https://code.visualstudio.com/download
1. Click on the Configuration icon on the bottom left.
1. Click on **Manage Extensions**.
1. Install the **PlatformIO IDE** extension.
1. Once installed you may have to install some additional packages that will be automatically suggested.
1. Click on the **PlatformIO Home** button (little house icon on the bottom toolbar).
1. Click on **Platforms** Button.
1. Install the **Espressif 32** platform.
 
That's it! You have everything you need. Read the next sections below.

***

## Clone or Download the Project 
1. Go to your development directory (Ex: dev, work, etc.)
1. URL: https://github.com/introlab/OpenIMU-MiniLogger.git
1. Use the **master** branch for stable code : 
`git clone -b master https://github.com/introlab/OpenIMU-MiniLogger.git`

## Opening the Project
Using PlatformIO in your favorite IDE :
1. Open the directory : **OpenIMU-MiniLogger/Firmware-Arduino** directory.
1.1 Alternatively, you can use the **OpenIMU-MiniLogger/Firmware-IDF** directory. It will soon be the reference firmware.
1. Build the project using the build button (checkmark icon)

## First Time Upload (for new boards)
1. Make sure the OpenIMU-Minilogger hardware is connected to your USB port.
1. Uncomment the `//#define FIRSTBOOT` line in the main.cpp file.
   1. **This is required only the first time we upload the code to a new board.**
1. Click on **Build** to build the project.
1. Hold the power button while uploading (you have 12 seconds to upload).
   1. Click on **Upload** to upload the project to the board. 
   1. On success, release the power button.
   1. On failure, redo this step.
1. Make sure the led is flashing.
1. Comment the `#define FIRSTBOOT` line again in the main.cpp file.
1. Follow the **Standard Build & Upload** procedure.

## Standard Build & Upload
1. [Make sure you have installed the FTDI driver (if required)](http://www.ftdichip.com/Drivers/VCP.htm)
1. Make sure the OpenIMU-Minilogger hardware is connected to your USB port.
1. Click on the **Build** button.
1. Click on the **Upload** button.
1. Enjoy!


## Serial Monitor Configuration
1. Make sure RTS and DTR are off.
2. Use 115200 baud rate.
Terminal Command :
-> pio device monitor --baud 115200 --dtr 0 --rts 0 (--port COM5) 