Default firmware configuration.


One second of logging data contains:

### Timestamp 
**4 bytes** -> Integer --> Unix time since epoch in seconds

### IMU
**1800 bytes** -> Floats --> 9 axis x 4 bytes @ 50 Hz (G, deg/sec, uTesla)

### GPS
** 13 bytes**  --> 1 Bool (GPS Fix), 3 Floats (latitude, longitude, altitude)
