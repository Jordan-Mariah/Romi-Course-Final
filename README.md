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
| `PIDcontroler.py`: Feedback control values|
|`tshare.py`: shares class set we can share values between classes- done via main
| `line_calibration.py`, `IMU_calibration.py`: saves loaded sensor calibration for IR sensor and IMU|

## Needed Hardware
-Pololu drive chassis for Romi with 2 geared DC motors, quadrature encoders, and motor drivers [add motor/driver model numbers].
- STM32L476RG Nucleo microcontrolle run with micropython and pyb imports
- Pololu QTR-series 13-channel analog reflectance sensor array [confirm exact model].
- Bosch BNO055 IMU 
- Left and right mechanical bump-switch for Romi/TI-RSLK MAX with left (#3673) switches and right (#3674) switches.
- USB to USB- B macro comms cable and a serial terminal such as PuTTY for communication between Romi and serial terminal

## Needed Firmware
- All application modules, including `maneuver_request.py` and `sensor_data.py`.
- Compatible `cotask.py`, `observer.py`, and `discrete_pi.py` modules. These are imported even when their optional features are not selected.


## Pin connections
The MCU pin mapping is shown for connection of the Nucleo STM32L476RG to drivers, sensors and power rails

| Nucleo pin and Peripheral connection |
| PA10: Left motor driver sleep/enable (SLP) |
| PB5: Left motor driver direction (DIR) |
| PB6: Left motor driver PWM |
| PB4: Right motor driver sleep/enable (SLP) |
| PA9: Right motor driver direction (DIR) |
| PA8: Right motor driver PWM |
| PA15: Left encoder channel A |
| PB3: Left encoder channel B |
| PC6: Right encoder channel A |
| PC7: Right encoder channel B |
| PB10: IMU I2C clock (SCL) |
| PB11: IMU I2C data (SDA) |
| PA0: Reflectance sensor channel 1 |
| PA1: Reflectance sensor channel 2 |
| PA4: Reflectance sensor channel 3 |
| PA6: Reflectance sensor channel 4 |
| PA7: Reflectance sensor channel 5 |
| PB0: Reflectance sensor channel 6 |
| PB1: Reflectance sensor channel 7 |
| PC0: Reflectance sensor channel 8 |
| PC1: Reflectance sensor channel 9 |
| PC2: Reflectance sensor channel 10 |
| PC3: Reflectance sensor channel 11 |
| PC4: Reflectance sensor channel 12 |
| PC5: Reflectance sensor channel 13 |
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

## Notes
The course strategy uses fixed distances and absolute IMU headings, so starting orientation, calibration, and wheel traction affect performance. See the portfolio for verified course results and remaining limitations.

Team members: Maddox Wintzer, Jordan Reichhardt
Site source and republishing instructions: **[add ]**
External code credits: **[add]**
