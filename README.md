# ACCIDENT-DETECTION
VEHICLE ACCIDENT DETECTION USING ESP VIBRATION SENSOR GPS GSM BUZZER SIM
# Vehicle Accident Detection and Alert System

An ESP32-based prototype that monitors vehicle motion and vibration,
detects programmed possible-accident conditions, activates a buzzer,
obtains GPS coordinates, and sends an SMS alert to a predefined contact
using a GSM module.

> **Important:** This is an educational prototype, not a certified
> vehicle-safety device. It may produce false alerts or fail to detect
> an incident. It must not replace emergency services, safe driving
> practices, or a certified crash-detection system.

## 1. Project overview

The system uses an ESP32 DevKit V1 as its main controller. The MPU6050
measures acceleration and angular motion, while the SW-420 detects
vibration. When the programmed detection conditions are met, the ESP32
activates the buzzer, reads the location from the NEO-6M GPS module, and
uses the SIM800L GSM module to send an SMS containing an alert and the
available coordinates.

## 2. Hardware components

  ------------------------------------------------------------------------
  Component                                 Quantity Purpose
  --------------------- ---------------------------- ---------------------
  ESP32 DevKit V1                                  1 Main controller
  (30-pin)                                           

  MPU6050 GY-521                                   1 Measures acceleration
                                                     and angular motion

  NEO-6M GPS module                                1 Provides latitude and
  with antenna                                       longitude

  SIM800L GSM module                               1 Sends SMS alerts over
                                                     the cellular network

  SW-420 vibration                                 1 Detects vibration
  sensor                                             

  KY-012 active buzzer                             1 Provides an audible
                                                     alert

  LM2596 buck converter                            1 Steps down and
                                                     regulates the input
                                                     supply

  Breadboard and jumper                    As needed Prototyping and
  wires                                              connections

  Suitable external                                1 Powers the prototype
  power source                                       
  ------------------------------------------------------------------------

## 3. Software requirements

-   Arduino IDE
-   ESP32 board support package
-   Appropriate libraries used by the project code (for example, a
    compatible MPU6050 library and TinyGPS++)
-   A SIM card and a supported cellular network for the SIM800L

Install the libraries required by the actual sketch through Arduino
IDE's Library Manager. Library names and APIs can differ, so use the
versions compatible with your code.

## 4. System operation

1.  The ESP32 starts and initializes the sensors and serial
    communication.
2.  The MPU6050 and SW-420 provide motion and vibration readings.
3.  The program checks the readings against the accident-detection
    conditions configured in the code.
4.  If those conditions are met, the ESP32 activates the buzzer.
5.  The GPS module is checked for a valid location fix.
6.  The GSM module is instructed to send an SMS to the configured
    emergency contact.
7.  The message includes the alert and GPS coordinates when a valid fix
    is available.

## 5. Example pin connections

The following is the proposed pin mapping used in the project
description. Confirm it against the final wiring and source code before
powering the circuit.

  Module        Module pin       ESP32 connection
  ------------- ---------------- ---------------------------------
  MPU6050       SDA              GPIO 21
  MPU6050       SCL              GPIO 22
  SW-420        Digital output   GPIO 27
  GPS NEO-6M    TX               GPIO 16 (ESP32 RX)
  GPS NEO-6M    RX               GPIO 17 (ESP32 TX), if required
  SIM800L       TX               GPIO 26 (ESP32 RX)
  SIM800L       RX               GPIO 25 (ESP32 TX)
  Buzzer        Signal           GPIO 18
  All modules   GND              Common ground

UART RX/TX connections are crossed: module TX connects to controller RX,
and module RX connects to controller TX. Check the voltage levels and
interface requirements of each board before connecting.

## 6. Power-supply notes

-   Do not power the SIM800L directly from the ESP32 3.3 V pin or assume
    that a USB connection can supply its current peaks.
-   Use a suitable regulated supply for the exact SIM800L board,
    following its manufacturer's voltage and current requirements. A
    bare SIM800L module commonly requires a supply around 4 V with
    substantial peak-current capability; breakout boards may differ.
-   Set and verify the LM2596 output with a multimeter **before**
    connecting a module. Never adjust the converter while it is
    connected to sensitive electronics.
-   Connect grounds together so the controller and modules share a
    reference.
-   Check the voltage requirements of the GPS, sensors, and buzzer
    before powering them. Do not apply 5 V to an ESP32 GPIO.

## 7. Configuration before running

In the Arduino sketch, configure: - The emergency phone number,
including the appropriate country code. - The sensor thresholds and
detection logic. - The UART baud rates for GPS and GSM. - The pin
assignments to match the actual wiring.

Do not publish personal phone numbers, SIM details, passwords, or other
private information in a public repository.

## 8. Upload and testing

1.  Connect the ESP32 to the computer using a data-capable USB cable.
2.  Select the correct ESP32 board and the COM port in Arduino IDE.
3.  Upload the sketch.
4.  Open Serial Monitor at the baud rate specified in the sketch.
5.  Test each module separately: sensor readings, GPS fix, GSM network
    registration and SMS, and buzzer operation.
6.  Test the integrated system in a controlled, stationary setup. Do not
    create a real road incident or perform dangerous vehicle tests.
7.  Record the actual results. Do not describe a function as working
    until it has been verified.

## 9. Example SMS format

``` text
ALERT: Possible Vehicle Accident Detected!
Latitude: <latitude>
Longitude: <longitude>
Please check the situation.
```

Coordinates should only be included when the GPS module reports a valid
fix. GPS reception may be poor indoors or where the antenna has a
restricted view of the sky.

## 10. Troubleshooting

  -----------------------------------------------------------------------
  Problem                             Checks
  ----------------------------------- -----------------------------------
  ESP32 COM port is missing           Try a data USB cable, another USB
                                      port, and the correct USB-to-serial
                                      driver for the board.

  Sketch does not upload              Confirm the selected board and
                                      port; close Serial Monitor; try the
                                      board's BOOT procedure if required.

  GPS coordinates are unavailable     Test outdoors with the antenna
                                      facing the sky and allow time for a
                                      satellite fix.

  GSM does not send SMS               Check SIM activation, signal,
                                      network compatibility, antenna,
                                      baud rate, AT-command responses,
                                      and stable module power.

  ESP32 resets when GSM transmits     Check that the GSM supply can
                                      handle current peaks and that
                                      wiring and grounding are sound.

  Buzzer does not sound               Check polarity, supply voltage,
                                      GPIO assignment, and whether the
                                      buzzer is active or passive.
  -----------------------------------------------------------------------

## 11. Applications

-   Educational demonstration of embedded systems and IoT concepts
-   Demonstration of sensor-based event detection
-   GPS-based location reporting
-   GSM-based SMS alert communication

## 12. Limitations and future improvements

**Current limitations** - Sensor thresholds may need calibration for
different mounting positions and vehicle conditions. - Sudden braking,
potholes, or rough roads may cause false detections. - GPS may not
provide a valid location in all environments. - GSM performance depends
on SIM activation, network availability, and power stability. - This
prototype is not validated for real-world emergency use.

**Possible future improvements** - Add a cancellation/countdown feature
to reduce false alerts. - Improve detection using calibrated sensor
fusion and extensive controlled testing. - Add a backup power source and
enclosure. - Add a mobile dashboard and event logging. - Validate
reliability and safety before any real-world deployment.

## 13. Project details

**Project:** Vehicle Accident Detection and Alert System\
**Project type:** Individual project\
**Department:** Electronics and Communication Engineering\
**Institution:** National Institute of Technology Agartala\
**Student name:** Durga Sri Suramsetty

------------------------------------------------------------------------

*Prepared as project documentation. Update the pin mapping, library
list, thresholds, phone-number configuration, and test results to match
the final hardware and Arduino sketch.*
