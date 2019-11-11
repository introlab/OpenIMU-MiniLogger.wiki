
# Menu

Each menu shows current date and time. Updated with the GPS data and internal Real Time Clock. When logging is enable, this information will change to the recording time and the log ID of the current data acquisition.

4 widgets are shown in each menu to display information about the device and to perform action when selected:

## Starting Menu

The starting menu is the main place where the logging and the file transfer will occur.

<img src="https://github.com/introlab/OpenIMU-MiniLogger/blob/hw-v2/docs/images/Starting_Menu.jpg" width="500"> 

1. **Battery Widget** : Voltage and Current consumption are shown in this section. When battery voltage is under 3.5V, the system is considered in low battery mode. The current Arduino firmware will last approximately 10 hours on a single charge. A led will turn on if the device is charging. No action when selected.
2. **GPS Widget** : Green if we have a GPS "fix". Red otherwise. The message of the widget will also tell if it is "fix" or not. No action when selected.
3. **Logging Widget** : Logging state is shown in the message of the widget and its color. White if _not Logging_ and blue for _logging_. If the widget is red, it means no SD Card is present. Selecting this widgets will change the state between logging and not logging.
4. **SD Card Widget** : There is two modes, either you are _connected_ or _diconected_ to USB. When connected, the SD card is connected to the computer for file transfer otherwise, its connected to the logger allowing to start logging. If the widget is red, it means no SD Card is present. Selecting this widget let you change between the two modes.

## Configuration Menu

The configuration menu let you configure the data acquisition of the IMU with different parameters and see the space left on the SD Card.

<img src="https://github.com/introlab/OpenIMU-MiniLogger/blob/hw-v2/docs/images/Config_Menu.jpg" width="500">

1. **Sample Rate Widget** : Rate at wich the IMU acquire data in Hz. By selecting it multiple time, you can change between 10,50,100,200 Hz.
2. **Gyroscope Range Widget** : Range of the gyroscope. By selecting it multiple time, you can change between 250,500,1000,2000 dps.
3. **Accelerometer Range Widget** : Range of the accelerometer. By selecting it multiple time, you can change between 2,4,8,16 g.
4. **SD Card Space Widget** : Tells you the space left on the SD Card. No action when selected. 

# Buttons
 
* **Power** : Turn the device On and Off.
* **Up** : Change between configuration menu and starting menu.
* **Select** : Perform the action of the widget selected.
* **Previous and Next** :  Let you move between the widgets available.

# Shutdown Screen
* System is shut down when the oled display is completely black and the led is no longer flashing. It is not consuming power. 

# Menu Actions

## Start/Stop Logging Data
1. Make sure an SD card is present
1. Go to the **Logging** Widget.
1. Press **Select Button** to start logging.
1. Press **Select Button** again to stop logging.

`Logging state will toggle ON/OFF. A new folder with a .mdat file inside will be created on the SD card every time the logger is started. Data is synchronized (flushed) at every second.`

* The size of the file will depend on the sample rate of the IMU and how long the data acquisition is. 

## Connecting to Computer for File Transfer
1. Go to the SD Card Widget
1. Press **Select Button** to Connect USB.
1. Press **Select Button** to Disconnect USB.

## Shutdown the logger
1. Turn Off the power switch.

`The device will shutdown and display Shutdown Screen. No power is consumed in this mode.`

# Recharging
* Connect the module to an USB port or charger. The module will charge in max 4-5 hours, depending on the residual charge of the battery. The Mini-Logger charges faster if powered down first since all the available power from USB is used to recharge the battery.

# Known Issues
* The device will reset when connecting to the USB port on Windows.
