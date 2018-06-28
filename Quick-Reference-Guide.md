This documentation is intended for testing with the Arduino firmware v0.1. It will be updated with the development of the platform.
# Status Screen and Buttons
![StatusScreen](https://github.com/introlab/OpenIMU-MiniLogger/blob/master/docs/images/StatusScreen.jpeg)

Information shown on the status screen :
* **Battery State** : Voltage and Current consumption are shown in this section. When battery voltage is under 3.5V, the system is considered in low battery mode. The current Arduino firmware will last approximately 10 hours on a single charge.
* **SD Card Mode** : There is two modes. In _Log_ mode the SD card is connected to the logger. In _USB_ mode the SD card is connected to the computer for file transfer. It will be seen as a mass storage device.
* **GPS State** : _Yes_ if we have a GPS "fix". No otherwise.
* **Date / Time** : Current date and time. Updated with the GPS data and internal Real Time Clock.
* **Logging State** : _ON_ if we are currently writing on the SD Card. _OFF_ otherwise.

## Buttons
Pressing any button will lead you to the configuration menu. 
* **Up** : Change menu selection up.
* **Select** : Activate menu selection.
* **Power / Down** :  If the device is shut down, this will turn on the device by holding the button for 1-2 seconds. The red LED on top of the screen flashes when the device is in operation. The button is also used for the "down" action in the menus. Finally, holding this button more than 12 seconds will perform **hard reset/shutdown** (battery disconnected from the CPU and system halt). Something will still be displayed on the e-ink screen because it retains it state even when not powered. However, the red LED on top of the screen will stop flashing, indicating that the device is not running.
* **Back** : Go back a level in the menus. From top level menu, this will lead to status screen.

# Shutdown Screen
![ShutdownScreen](https://github.com/introlab/OpenIMU-MiniLogger/blob/master/docs/images/ShutdownScreen.jpeg)
* System is shut down when you see this screen. It is not consuming power. The e-ink display shows the version of the system and the MAC address. Future release will include custom identification strings that will be displayed too.

# Menu Actions

## Start/Stop Logging Data
1. Go to the Start/Stop Log Menu Item
1. Press Select Button
1. Go to the Confirm Menu Item
1. Press Select Button

`Logging state will toggle ON/OFF. A new file with the .oimu extension will be created on the SD card every time the logger is started. Data is synchronized (flushed) at every second.`

* 1 hour of logging data = 6.29 MB
* 1 day of logging data = 151.03 MB
* 1 week of logging data = 1.03 GB
* 6 weeks = 6.19 GB

## Connecting to Computer for File Transfer
1. Go to the SD Card Menu Item
1. Press Select Button
1. Select PC Item for SD card connection to the PC via USB
1. Select ESP32 Item for SD card connection to the module

`SD Card State to be displayed on Status Screen : LOG=connected to device, USB=Connected to PC`

## Shutdown the logger
1. Go to the Shutdown Menu Item
1. Press Select Button
1. Go to the Confirm Menu Item
1. Press Select Button

`The device will shutdown and display Shutdown Screen. No power is consumed in this mode.`

# Recharging
* Connect the module to an USB port or charger. The module will charge in max 4-5 hours, depending on the residual charge of the battery. The Mini-Logger charges faster if powered down first since all the available power from USB is used to recharge the battery.

# Known Issues
* The device will reset when connecting to the USB port on Windows.
