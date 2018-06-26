This documentation is for the test Arduino firmware. It will be updated with the development of the platform.
# Status Screen
![StatusScreen](https://github.com/introlab/OpenIMU-MiniLogger/blob/master/docs/images/StatusScreen.jpeg)

Information shown on the status screen :
* **Battery State** : Voltage and Current consumption are shown in this section. When battery voltage is under 3.5V, the system is considered in low battery mode.
* **SD Card Mode** : There is two modes. In _Log_ mode the SD card is connected to the logger. In _USB_ mode the SD card is tonnected to the computer for file transfer.
* **GPS State** : _Yes_ if we have a GPS "fix". No otherwise.
* **Date / Time** : Current date and time. Updated with the GPS data.
* **Logging State** : _ON_ if we are currently writing on the SD Card. _OFF_ otherwise.