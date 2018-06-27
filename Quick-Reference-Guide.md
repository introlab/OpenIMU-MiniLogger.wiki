This documentation is for the test Arduino firmware. It will be updated with the development of the platform.
# Status Screen and Buttons
![StatusScreen](https://github.com/introlab/OpenIMU-MiniLogger/blob/master/docs/images/StatusScreen.jpeg)

Information shown on the status screen :
* **Battery State** : Voltage and Current consumption are shown in this section. When battery voltage is under 3.5V, the system is considered in low battery mode. The current Arduino firmware will last approximately 10 hours on a single charge.
* **SD Card Mode** : There is two modes. In _Log_ mode the SD card is connected to the logger. In _USB_ mode the SD card is connected to the computer for file transfer. It will be seen as a mass storage device.
* **GPS State** : _Yes_ if we have a GPS "fix". No otherwise.
* **Date / Time** : Current date and time. Updated with the GPS data.
* **Logging State** : _ON_ if we are currently writing on the SD Card. _OFF_ otherwise.

## Buttons
Pressing any button will lead you to the configuration menu. 
* **Up** : Change menu selection up.
* **Select** : Activate menu selection.
* **Power / Down** :  If the device is shut down, this will turn on the device by holding the button for 1-2 seconds. The button is also used for the "down" action in the menus. Finally, holding this button more than 12 seconds will perform hard shutdown (battery disconnected from the CPU and system halt).
* **Back** : Go back a level in the menus. From top level menu, this will lead to status screen.

# Shutdown Screen


# Menus

# Start/Stop Logging Data

# Recharging
* Connect the module to an USB port or charger. The module will charge in max 4-5 hours, depending on the residual charge of the battery. The Mini-Logger charges faster if powered down first since all the available power from USB is used to recharge the battery.

# Connecting to Computer for File Transfer

# Known Issues
