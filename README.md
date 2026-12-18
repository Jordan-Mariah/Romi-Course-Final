# ME 4305 — Romi Robot Final Project

[View the ME 4305 project portfolio](https://jordan-mariah.github.io/Romi-Course-Final/)
This portfolio includes a course diagram, theory and implimentation including notable firmware architecture, the main project task diagrma and releavant state disgrams for the final course implimentation. 

## About the project
Our Romi robot takes on an interactive course!! Throughout the course romi indifvidually controlls the left and right motors to maneuver in reponse to line sensor, imu, and bump sensor readings. Romi performs line following, heading controlled turns, a lane change, garrage navigation, a cup move, a loop-d-loop a slalom, and a reverse. Read more about the implimentation of each of these specific behaviors via the portfolio link.  



## Main files
All files are listed in ________ and were transfered from our Final_Old_new shared repositiory where most of the commits occured.
| File and Purpose |
| `main.py`: Initializes hardware, shared data, and the task scheduler |
| `taskcourse.py`: Goes through each of the course states and substates and requests maneuvers from taskmanuever.py|
| `taskmaneuver.py`: Converts individual maneuvers into wheel-speed requests send to taskmotor.py|
| `taskmotor.py`: Instantiated for both the left and right motors and updates motors using encoder feedback|
| `tasksensor.py`, `taskimu.py`: Publishes the course line and IMU measurements |
| `taskbump.py`, `taskbutton.py`: Indicates cotact with the wall, stop latch, and starting|
| `driver.py`, `encoder.py`, `IMU.py`, `line_sensor.py`: Hardware motor, encoder, IMU, and line senor drivers|
| `PIDcontroler.py`: Creates PIcontroller with feedforward style controll|
| `observer.py`:Motor state observer used in testing but final course implimentation used encoder based velocity feedback|
|`tshare.py`: shares class set we can share values between classes- done via main| 
| `line_calibration.py`, `IMU_calibration.py`: validate and saves loaded sensor calibration for IR sensor and IMU|
| `profiler_at_home.py`: print scheduler when memory allocation errors block 4305 scheduler|
| `taskuser.py`:provides user interface controll via serial. Is currently not scheduled in main for the final implimentation|
| `sensor_data.py`:type checking for data dictionary|
| `maneuver_request.py`: defines the type of each request value for ease of constucting final course|

## Needed Hardware
-Pololu drive chassis for Romi with 2 geared DC motors, quadrature encoders, and motor drivers [add motor/driver model numbers].
- STM32L476RG Nucleo microcontrolle run with micropython and pyb imports
- Pololu QTR-series 13-channel analog reflectance sensor array [confirm exact model].
- Bosch BNO055 IMU 
- Left and right mechanical bump-switch for Romi/TI-RSLK MAX with left (#3673) switches and right (#3674) switches.
- USB to USB- B macro comms cable and a serial terminal such as PuTTY for communication between Romi and serial terminal

## Needed Firmware
- All modules listed in the Main files
- `cotask.py`should be provided by instructor as installed micropython firmware


## Pin connections
The MCU pin mapping is shown for connection of the Nucleo STM32L476RG to drivers, sensors and power rails

| Nucleo pin and Peripheral connection |
| PA10: Left motor driver sleep/enable (SLP) |
| PB5: Left motor driver direction (DIR) |
| PB6: Left motor driver PWM |
| PB4: Right motor driver sleep/enable (SLP) |
| PA9: Right motor driver direction (DIR) |
| PA8: Right motor driver PWM |
| PA15: Left encoder channel(ch.) A |
| PB3: Left encoder ch. B |
| PC6: Right encoder ch. A |
| PC7: Right encoder ch. B |
| PB10: IMU I2C clock(SCL) |
| PB11: IMU I2C data(SDA) |
| PA0: Reflectance sensor ch. 1 |
| PA1: Reflectance sensor ch. 2 |
| PA4: Reflectance sensor ch. 3 |
| PA6: Reflectance sensor ch. 4 |
| PA7: Reflectance sensor ch. 5 |
| PB0: Reflectance sensor ch. 6 |
| PB1: Reflectance sensor ch. 7 |
| PC0: Reflectance sensor ch. 8 |
| PC1: Reflectance sensor ch. 9 |
| PC2: Reflectance sensor ch. 10 |
| PC3: Reflectance sensor ch. 11 |
| PC4: Reflectance sensor ch. 12 |
| PC5: Reflectance sensor ch. 13 |
| PC8: Right bump input |
| PC9: Left bump input |
| PC13: Onboard blue start/reset button |
| 3V3: IMU supply |
| GND: Common ground for connected peripherals |

This encapsualtes all Nucleo connections used for our project

## Setup and running
1. Install requires Micropython firmware for nucleo (cotask...)
2. Check the pin confgurations for POWER, all of the drivers, and sensors before turning Romi on. 
3. Copy the application modules to the board including main.py. These will need to be reuploaded or changed dirrectly through D:\drive durring testing.
4. Connect putty to the serial port by checking your usb comm port number in device manager and matching putty setting to that. This is only needed for testing and tunign if connected to the serial port and using TaskUser testing interface. Currently the selected track share in main is configured for "course" running and the TaskUser is not connected.
5. Calibrate the line sensors and IMU and place Romi in the starting position. After placing romi run a power cycle to initialize IMU is starting pose. 
6. Bress the blue user B1 button to start Romi on the course.


## User Interface and testing Instructions
- To use the user interface for testing set the share **selected_track = Share("test", str)** then configure your specific tests within TaskCourse. 
- Keep the Romi connected via serial. Press ctr+c in the serial terminal to restart the program or ctrl+d in the the serial terminal to restart. 
- If a fault latch stops the Romi then hold the user button for 2 seconds to restart or powercycle the Romi for a full restart. 

Team members: Maddox Wintzer, Jordan Reichhardt

Credits: 
[1] C. Refvem, “ME 4305 course notes.” Accessed: Dec. 18, 2026. [Online]. Available: https://charlierefvem.github.io/ME4305/
