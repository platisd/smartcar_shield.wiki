## Introduction
Here you can find the [Smartcar shield](https://github.com/platisd/AndroidCar/) library's API documentation that will allow you to control the Smartcar platform and read data from various sensors on it. You can find the various accessible API components as well as usage examples. If you want to review how these components are used in a common sketch, please refer to the [Example sketches](Example-sketches) section. Currently, the library supports the following sensors:

* The the **HC-SR04, SRF05 and SRF08** ultra sound sensors that measure distance.
* The **SHARP GP2D120, GP2Y0A02 and GP2Y0A21** infrared sensors  that measure distance.
* The **L3G4200D** gyroscope, which returns angular displacement from an initial position.
* A **wheel encoder**, which returns pulses that can be mapped to centimeters.

You can use as many infrared and ultra sound sensors your development platform allows. They should all be running independently from each other. Moreover, when using the Arduino IDE, the available API components will be color-coded after being typed, which should help you acclimatize yourself and review code faster.

## Contents
* [Dependencies](#dependencies)
* [API Components](#api-components)
    * [Car(unsigned short orientation)](#carunsigned-short-orientation)
        * [void begin()](#void-begin)
        * [void setSpeed(float speed)](#void-setspeedfloat-speed)
        * [void setAngle(int degrees)](#void-setangleint-degrees)
        * [int getSpeed()](#int-getspeed)
        * [int getAngle()](#int-getangle)
        * [void stop()] (#void-stop)
        * [void enableCruiseControl(float Kp, float Ki, float Kd, unsigned short frequency)](#void-enablecruisecontrolfloat-kp-float-ki-float-kd-unsigned-short-frequency)
        * [void disableCruiseControl()](#void-disablecruisecontrol)
        * [void updateMotors()](#void-updatemotors)
        * [void go(int centimeters)](#void-goint-centimeters)
        * [void rotate(int degrees)](#void-rotateint-degrees)
        * [void setMotorSpeed(int leftMotorSpeed, int rightMotorSpeed)](#void-setmotorspeedint-leftmotorspeed-int-rightmotorspeed)
    * [Sonar()](#sonar)
        * [void attach(int triggerPin, int echoPin)](#void-attachint-triggerpin-int-echopin)
        * [unsigned int getDistance()](#unsigned-int-getdistance)
        * [unsigned int getMedianDistance()](#unsigned-int-getmediandistance)
        * [unsigned int getMedianDistance(int iterations)](#unsigned-int-getmediandistanceint-iterations)
    * [Sharp_IR()](#sharp_ir)
        * [void attach(int IR_pin)](#void-attachint-ir_pin)
        * [unsigned int getDistance()](#unsigned-int-getdistance-1)
        * [unsigned int getMedianDistance()](#unsigned-int-getmediandistance-1)
        * [unsigned int getMedianDistance(int iterations)](#unsigned-int-getmediandistanceint-iterations-1)
    * [Odometer()](#odometer)
        * [int attach(int odometerPin)](#int-attachunsigned-short-odometerpin)
        * [void begin()](#void-begin-1)
        * [unsigned int getDistance()](#unsigned-int-getdistance-2)
        * [void detach()](#void-detach)
    * [Gyroscope()](#gyroscope)
        * [void attach()](#void-attach)
        * [void begin()](#void-begin-2)
        * [void update()](#void-update)
        * [int getAngularDisplacement()](#int-getangulardisplacement)
        * [void stop()](#void-stop)
    * [Razorboard()](#razorboard)
        * [void attach(HardwareSerial *razorSerial)](#void-attachhardwareserial-razorserial)
        * [boolean available()](#boolean-available)
        * [String readLine()](#string-readline)
        * [String readLastLine()](#string-readlastline)
        * [int getHeading()](#int-getheading)
        * [int getLatestHeading()](#int-getlatestheading)

## Dependencies
In order to start using the library in your Arduino sketch, you have to include the Smartcar shield library and the Wire library (for the Gyroscope and the SRF08 sensor). You can achieve that in the *standard C/C++* way, by using the `#include` statements like this:

```arduino
#include <Wire.h>
#include <Smartcar.h>
```

The above lines must be written **every** time, if you want to use the Smartcar shield library.

## API components
### Car(unsigned short orientation)
The constructor of a Car instance. You have to _instantiate_ a Car in order to be able to control it. You should do this _before_ your `void setup()` function in order for the instance variable to be globally accessible in your sketch and after the include statements.

**Note:** the method can _optionally_ receive one argument, specifying the orientation of the shield and whether the terminals intended for the right motors are connected to the right and the left to the left. If you have followed the default setup, you do not need to supply any argument. In the opposite case, you will need to supply ``Car::INVERTED`` as an argument to the constructor.

**Note:** If you are going to utilize sensors to enrich the car's movement (i.e. `go`, `rotate` or cruise control) then you **must** instantiate the Car **after** the sensors.

**Example**
```arduino
#include <Wire.h>
#include <Smartcar.h>

Car car;
//Car car(Car::INVERTED); //could have also been used like this if you want to use inverted orientation

void setup(){
  // put your setup code here, to run once:
}

void loop(){
  // put your main code here, to run repeatedly:
}
```

### void begin(Odometer encoder1, Odometer encoder2, Gyroscope gyro);
Always use this function **first** in the `void setup()` in order to initialize the car. This function initializes the motor pins.

**Note:** The method can _optionally_ receive up to three arguments, depending on the functionality you want to achieve. If you just want to move the car manually around, then you do not need to provide any arguments. If you want the car to rotate at specified degrees (using ``rotate(int degrees)``), you should  provide a gyroscope as an argument and/or if you want the car to move at specified distances and be able to be in cruise control mode, you should attach one or two encoders. If you want the full functionality, provide all three arguments (recommended).

**Note:** Please **always** instantiate the sensors _before_ the Car!

**Example**

The Smartcar basic setup
```arduino
Car car();
```
A Smartcar that is able to rotate
```arduino
Car car(gyro); //car that is able to rotate
```
A Smartcar that is able to go to specific distances and do basic cruise control
```arduino
Car car(encoderRight);
```
A Smartcar that is able to go to specific distances and do basic cruise control
```arduino
Car car(encoderRight, encoderLeft);
```
A Smartcar that is able to rotate, go to specific distances and do basic cruise control
```arduino
Car car(encoderRight, gyro);
```
A Smartcar that is able to rotate, go to specific distances and do cruise control
```arduino
Car car(encoderRight, encoderLeft, gyro);
```
### void setSpeed(float speed)
Set the speed that the motors will run. The variable `int speed`, is in reality how much you want to deviate from the "neutral" (immobilized) state. The method will receive two kind of arguments, depending on whether we are on the cruise control mode or not. If we are on cruise control, then its input is the actual (ground) speed of the car, in meters/sec. The car will try to maintain that speed, regardless of how heavy it is, or how charged the batteries are. If we are not on cruise control, then the input corresponds to the (PWM) signal that is fed to the motors. Its range is from 0 (immobilized) to 255 (full speed).
In both cases, the sign of the argument implies the direction that the car will move, with positive making the car move forward and negative, backward. Furthermore, if an out of range value is supplied, either too large or too small, it will be constrained to the maximum and minimum allowed values respectively. You can find the maximum and minimum allowed speed for both modes in [Car.cpp](https://github.com/platisd/smartcar-shield/blob/master/Car.cpp) and particularly the values `MAX_FRONT_RAW_SPEED`, `MAX_BACK_RAW_SPEED`, `MAX_BACK_CRUISE_SPEED` and `MAX_FRONT_CRUISE_SPEED`.

**Example**

If cruise control mode is OFF: Set the speed to 200, moving forward
```arduino
car.setSpeed(200);
```
If cruise control mode is OFF: Set the speed to 255, moving backward
```arduino
car.setSpeed(-255);
```
If cruise control mode is ON: Set the speed to 1.5 meters per second, moving forward
```arduino
car.setSpeed(1.5);
```
If cruise control mode is ON: Set the speed to 2 meters per second, moving backward
```arduino
car.setSpeed(-2);
```

### void setAngle(int degrees)
Sets the steering wheel angle, that will allow you to steer the car. As an argument, you supply how many degrees you want to deviate from going straight which is at 0 degrees. If you want to turn left, then you should supply an argument with a negative value, while if you want to turn right, then the argument should contain a positive value. The maximum degrees the car can deviate towards the left or right from the middle position which is defined in `STRAIGHT_WHEELS`, can be found in `MAX_RIGHT_DEGREES` and `MAX_LEFT_DEGREES` at [Car.cpp](https://github.com/platisd/smartcar-shield/blob/master/Car.cpp).
The vehicle will turn, using the speed that is already set, using `setSpeed`. If it is stopped, then setting an angle will not do anything, until setting a speed.
Unless the car is equipped with a servo motor that handles the steering, then it can only simulate the steering, by making the motors on one of its sides, run faster than the other. For example, turning 45 degrees left, means that the left side motors, run at half the set speed than their right side counterparts. In order for the car to turn 90 degrees to the right, the right side's motors are immobilized, while left side motors run at the specified speed. While on cruise control, the vehicle will try to simulate a differential axis while turning, by keeping the total combined rate of rotation of the two motors, stable. Keep this in mind, when you have attached just one encoder.

**Example**

Set the angle to 20 degrees to the left
```arduino
car.setAngle(-20);
```
Set the angle to 60 degrees to the right
```arduino
car.setAngle(60);
```
Set the angle to 0, in order to move straight
```arduino
car.setAngle(0);
```

### int getSpeed()
During cruise control mode, it returns the actual ground speed of the vehicle, which is not necessarily the same as the one supplied by the user. Otherwise, it returns the speed (PWM frequency value) supplied by the user. If the user has previously supplied an out of range value in `setSpeed(int speed)` then `getSpeed()` will return the valid value that was actually used.

**Example**
```arduino
car.setSpeed(200); //a valid PWM value
int currentSpeed = car.getSpeed(); //currentSpeed == 200
car.setSpeed(-5550); //an invalid value
currentSpeed = car.getSpeed(); //currentSpeed == -255 or whatever the minimum allowed speed is
```

### int getAngle()
Returns the speed currently supplied by the user. If the user has previously supplied an out of range value in `setAngle(int degrees)` then `getAngle()` will return the valid value that was actually used.

**Example**
```arduino
car.setAngle(-25); //a valid value
int currentAngle = car.getAngle(); //currentSpeed == -25
car.setAngle(300); //an invalid value
currentAngle = car.getAngle(); //currentSpeed == 90 or whatever the maximum degrees are
```

### void stop()
Makes a good effort to stop the car. Due to the absence of dynamic breaking, there is no way to force the wheels to "lock", in order to prevent movement. This method tries to spin the wheels towards the opposite direction for a very small amount of time, but does _not_ guarantee that the vehicle will immediately stop, due to inertia.

**Example**
```arduino
car.stop();
```

### void enableCruiseControl(float Kp, float Ki, float Kd, unsigned short frequency)
Enables the cruise control mode. When the vehicle is in this mode, it tries to maintain its ground speed, as measured by the encoders. The speed will be stable, regardless of the weight of the car or the battery voltage.

**Note:** The arguments of this method are _optional_. Insert your own if you wish to optimize the PID controller algorithm. For more information on how to do that, please refer to the [FAQ].
**Note:** In order to use cruise control, you must have used at least one encoder in the `Car::begin` function.
**Note:** In order to use controls, you have to put the `updateMotors` method in the `loop`.

**Example**

Using the default PID values:
```arduino
car.enableCruiseControl();
```
Using custom PID values. The first value is the P, the second is the I, the third is the D and the last one is the frequency that the controller algorithm is updated. You do not have to provide all of the arguments. If you want to just define the P,I and D values leaving the frequency as is, then just don't provide a fourth argument.
```arduino
car.enableCruiseControl(2.0,0,5.0,60);
```

### void disableCruiseControl()
Disables the cruise control mode and puts the car back into the normal mode, where you can provide a speed directly to the motors. Be aware, that after exiting cruise control mode, the motors will keep spinning at the same speed and direction they used to in the previous mode.

**Example**
```arduino
car.disableCruiseControl();
```

### void updateMotors()
Allows the car to maintain a stable speed by updating the PID controller. If you want to use cruise control, then this **must** be in the main `loop`. If the vehicle is not in cruise control mode, this method will have no effect.

**Example**
```arduino
void loop(){
   car.updateMotors();
}
```

### void go(int centimeters)
Allows the vehicle to travel the specified distance in centimeters. The sign of the value, implies the direction, with positive values causing the car to drive forward for the specified distance and the negative ones, backward.

**Note:** In order to use this method, you must have used at least one encoder in the `Car::begin` function. If you haven't, this method will have no effect.

**Example**

Drive 100 centimeters (1 meter) forward
```arduino
car.go(100);
```
Drive 50 centimeters backward
```arduino
car.go(-50);
```

### void rotate(int degrees)
Allows the vehicle to rotate around its axis according to the specified degrees. The sign of the value, implies the direction, with positive values causing the car to rotate clockwise and the negative values, counter clockwise. The car rotates by having the motors on one side spinning and the other side immobilized.

**Note:** In order to use this method, you must have used a gyroscope in the `Car::begin` function.  If you haven't, this method will have no effect.
**Note:** Do not expect absolute accuracy using this method. Apart of the gyroscope's hardware limitations, even if the car stops spinning the wheels when it has reached the desired degree, due to inertia there can be some drift. You could always try and improve the accuracy of rotation, using code.

**Example**

Rotate 90 degrees clockwise
```arduino
car.rotate(90);
```
Drive 60 degrees counter clockwise
```arduino
car.rotate(-60);
```
### void setMotorSpeed(int leftMotorSpeed, int rightMotorSpeed)
Use this method to manually control the speed on each side of the car. Use this method if you want to drive the vehicle in a totally customized manner. The first argument is intended for the left motor and the second argument controls the right motor. The range of the values is the same as with `setSpeed` when not in the cruise control mode. The sign of the values implies direction, where positive stands for forward and negative for backward.

**Note:** This won't work while cruise control is enabled.

**Example**

A movement equivalent to:
``
car.setSpeed(200);
car.setAngle(0);
```
```arduino
car.setMotorSpeed(200,200);
```
Rotating fast around its axis, counter clockwise, spinning wheels on both sides.
```arduino
car.setMotorSpeed(-200,200);
```

### SR04(unsigned int maxDistance)
The constructor of an SR04 instance, representing programmatically an HC-SR04 ultra sound sensor that measures distance. You have to _instantiate_ an SR04 in order to be able to read data from it. You should do this _before_ your `void setup()` function in order for the object variable to be globally accessible in your sketch and after the include statements. Don't forget that you can instantiate many sensors, as long as they are on different pins.

**Note:** Optionally, you can provide an argument which will set the maximum distance the sensor will measure. The default value is set to 70 and is defined by the DEFAULT_MAX_US_DISTANCE in [SR04.cpp](https://github.com/platisd/smartcar-shield/blob/master/SR04.cpp). The HC-SR04 sensor, theoretically can detect distances up to 4 meters, however practically measurements over 120 centimeters become increasingly unreliable.

**Note:** In order to ensure compatibility with the previous iterations of this library, you can use the alias `Sonar` instead of SR04 if you wish, however it is not guaranteed that this convention will remain in the long run.

**Example**
```arduino
#include <Wire.h>
#include <Smartcar.h>

SR04 rearSonar;
//It's the same as: Sonar rearSonar;


void setup(){
/* put your setup code here to run once */
}
void loop(){
/* your main loop code here to run repeatedly */
}
```
### void attach(unsigned short triggerPin, unsigned short echoPin)
Always use this function **first** in the `void setup()` in order to initialize the HC-SR04 sensor and define the pins that it will be connected to, namely the echo pin and the trigger pin. Don't forget that you can attach many sensors as long as they are on different pins. **Note:** It does not really matter if you use an `int` instead of `unsigned short`, as arguments, as long as you remember that pins are almost always a small natural number.

```arduino
#include <Wire.h>
#include <Smartcar.h>

SR04 rearSonar;
const int TRIG_PIN = 38; //sensor's trig pin
const int ECHO_PIN = 39; //sensor's echo pin

void setup(){
    rearSonar.attach(TRIG_PIN, ECHO_PIN);
}
````

### unsigned int getDistance()
Get the distance measured by the specific ultra sound sensor in centimeters. The default maximum distance the sensor can detect is set to 70 and is defined by the DEFAULT_MAX_US_DISTANCE in [SR04.cpp](https://github.com/platisd/smartcar-shield/blob/master/SR04.cpp). The HC-SR04 sensor, theoretically can detect distances up to 4 meters, however in practice, measurements over 120 centimeters become increasingly unreliable. If nothing was found within the appropriate range, `0` will be returned instead, as an indication of an error.

**Example**
```arduino
#include <Wire.h>
#include <Smartcar.h>

SR04 rearSonar;
const int TRIG_PIN = 38; //sensor's trig pin
const int ECHO_PIN = 39; //sensor's echo pin

void setup(){
    Serial.begin(9600);
    rearSonar.attach(TRIG_PIN, ECHO_PIN);

}
void loop(){
    int distance = rearSonar.getDistance(); //get distance detected by rearSonar
    Serial.println(distance); // print the traveled distance
    delay(200); //run the above every 200 milliseconds
}
```

### unsigned int getMedianDistance(short iterations)
Get the _median_ distance of the last **5** measurements by the specific sensor, in centimeters. Expect a small delay, between the measurements, of approximately 20 milliseconds when using this method. This is a simple and handy filter for the ultra sound sensor measurements.

**Note:** Optionally, you can provide an argument to the method in order to manually set the amount of measurements that will be conducted and from which, the median measurement will be returned. 

**Example**
```arduino
int rearDistance = rearSonar.getMedianDistance(); //get the median of the last 5 measurements

int reallyFilteredDistance = rearSonar.getMedianDistance(10); //get the median of the last 3 measurements
```

### SRF08()
The constructor of an SRF08 instance, representing programmatically an SRF08 ultra sonic sensor that measures distance. You have to _instantiate_ an SRF08 in order to be able to read data from it. You should do this _before_ your `void setup()` function in order for the object variable to be globally accessible in your sketch and after the include statements. Don't forget that you can instantiate many sensors, as long as they are on the I2C bus. The SRF08 is generally better than the HC-SR04, however is more complex. Please refer to this [white paper](http://www.robot-electronics.co.uk/htm/srf08tech.html) if questions regarding the usage arise.

**Example**
```arduino
#include <Wire.h>
#include <Smartcar.h>

SRF08 frontSensor;

void setup() {
 // put your setup code here, to run once:
}

void loop() {
// put your main code here, to run repeatedly:
}
```

### void attach(uint8_t address)
Always use this function **first** in the `void setup()` in order to initialize the SRF08 sensor and define its I2C address. If no address is provided, then the SRF08 default address (0x70 or 112) will be used instead. If you are planning to use more than one SRF08 ultrasonic sensor, you have to assign them different addresses. In case you do not know which is the I2C address of a particular SRF08 sensor, run the [I2C scanner](http://gammon.com.au/forum/?id=10896&reply=6#reply6) sketch, by Nick Gammon. Remember that you cannot use an SRF08 sensor, without attaching it first.

```arduino
#include <Wire.h>
#include <Smartcar.h>

SRF08 frontSensor;

void setup() {
  frontSensor.attach(0x73); //attach the srf08 sensor with the address 0x73 (or 115)
}
````

### unsigned int getDistance()
Get the distance measured by the specific ultra sound sensor in centimeters. The maximum distance that the ultra sound sensor can measure in real life conditions is set around 600 centimeters. The sensor's default range is set to measure such distances. By default, the sensor will need 70 milliseconds in order to perform such a measurement. If nothing was found within the appropriate range, `0` will be returned instead, as an indication of an error.

**Example**
```arduino
#include <Wire.h>
#include <Smartcar.h>

SRF08 frontSensor;

void setup(){
  Serial.begin(9600);
  frontSensor.attach(116); //attach the srf08 sensor with the address 0x74 (or 116)

}
void loop(){
    int distance = frontSensor.getDistance(); //get distance detected by frontSensor
    Serial.println(distance); // print the traveled distance
    delay(200); //run the above every 200 milliseconds
}
```

### unsigned int getMedianDistance(short iterations)
Get the _median_ distance of the last **5** measurements by the specific sensor, in centimeters. Expect a small delay, between the measurements, of approximately 70 milliseconds (by default, unless manually changed using the appropriate commands) when using this method. This is a simple and handy filter for the ultra sound sensor measurements.

**Note:** Optionally, you can provide an argument to the method in order to manually set the amount of measurements that will be conducted and from which, the median measurement will be returned. 

**Example**
```arduino
int rearDistance = rearSonar.getMedianDistance(); //get the median of the last 5 measurements

int reallyFilteredDistance = rearSonar.getMedianDistance(10); //get the median of the last 3 measurements
```

### void setGain(uint8_t gainValue)
By default, the SRF08 sensor measurements last 70 milliseconds. If you need to measure distances faster then you need to set a default gain, range and ping delay manually, during `setup()`. You can find more information about this [here](http://www.robot-electronics.co.uk/htm/srf08tech.html). The allowed range for gain values is from 0 to 31. There is no rule about which combinations of values work for every range. Some **empirical** range, gain and ping delay combinations are listed below. Please beware that these might not apply in your setting. Experiment and adapt accordingly.

> **Settings:** Gain: 31 Range: 7 Delay: 6 

> **Results:** Maximum range: 34 centimeters - Measurements every 6 milliseconds

> **Settings:** Gain: 0 Range: 23 Delay: 11

> > **Results:** Maximum range: 103 centimeters - Measurements every 11 milliseconds

> **Settings:** Gain: 10 Range: 35 Delay: 15

>**Results:** Maximum range: 155 centimeters - Measurements every 15 milliseconds

**Example**

```arduino
frontSensor.setGain(31);
```

### void setRange(uint8_t rangeValue)
By default, the SRF08 sensor measurements last 70 milliseconds. If you need to measure distances faster then you need to set a default gain, range and ping delay manually, during `setup()`. You can find more information about this [here](http://www.robot-electronics.co.uk/htm/srf08tech.html). The maximum range the sensor can measure, is calculated by the following formula, for a result in centimeters: `(rangeValue + 1) * 4.3`. Remember, that just setting the range, will not change the delay between the measurements or how fast the measurements can be initiated. If you need to do that, then you will have to set the rest of the values as well. There is no rule about which combinations of values work for every range. Some **empirical** range, gain and ping delay combinations are listed below. Please beware that these might not apply in your setting. Experiment and adapt accordingly.

> **Settings:** Gain: 31 Range: 7 Delay: 6 

> **Results:** Maximum range: 34 centimeters - Measurements every 6 milliseconds

> **Settings:** Gain: 0 Range: 23 Delay: 11

> > **Results:** Maximum range: 103 centimeters - Measurements every 11 milliseconds

> **Settings:** Gain: 10 Range: 35 Delay: 15

>**Results:** Maximum range: 155 centimeters - Measurements every 15 milliseconds

**Example**

```arduino
frontSensor.setRange(23); //for maximum range of 103 centimeters
```

### void setPingDelay(uint8_t milliseconds)
By default, the SRF08 sensor measurements last 70 milliseconds. If you need to measure distances faster then you need to set a default gain, range and ping delay manually, during `setup()`. You can find more information about this [here](http://www.robot-electronics.co.uk/htm/srf08tech.html). Use this method to set the delay between the measurements. Remember, that just setting this delay, does not by itself mean that the sensor will be able to initiate measurements faster or have a shorter range. If you need to do that, then you will have to set the rest of the values as well. There is no rule about which combinations of values work for every range. Some **empirical** range, gain and ping delay combinations are listed below. Please beware that these might not apply in your setting. Experiment and adapt accordingly.

> **Settings:** Gain: 31 Range: 7 Delay: 6 

> **Results:** Maximum range: 34 centimeters - Measurements every 6 milliseconds

> **Settings:** Gain: 0 Range: 23 Delay: 11

> > **Results:** Maximum range: 103 centimeters - Measurements every 11 milliseconds

> **Settings:** Gain: 10 Range: 35 Delay: 15

>**Results:** Maximum range: 155 centimeters - Measurements every 15 milliseconds

**Example**

```arduino
frontSensor.setPingDelay(6); //measurements last 6 milliseconds, this is probably the fastest it can get
```

### void changeAddress(uint8_t newAddress)
Use this method in order to change the address of an SRF08 sensor. This way, you can use more than one at a time, all of them connected to the I2C port. To make sure that everything works as it should, please have one sensor connected at a time, when you run this method. In order to change a sensor's address, you will have to know its current address and use `attach` in the beginning as usual. Then, use this method, to provide a new address for the sensor. The allowed range of addresses is from 112 to 127. After changing the sensor's address, you can continue working with it (the object's address is also updated), however after rebooting the Arduino, you will not be able to `attach` it anymore, as it will have the new address and `attach` will not work, as it will still be using the old address.

```arduino
void setup(){
  frontSensor.attach(115); //attach the sensor using the old address
  frontSensor.changeAddress(113); //change its address to 113
}
```

### unsigned int getLightReading()
The SRF08 sensor, comes equipped with a light intensity sensor which returns an integer that represents how bright is the detected light. In complete darkness, the sensor returns a value of minimum 2-3 and at a very bright environment, the biggest value it can return is 248. Its readings are not particularly stable, however it can be used in occasions where the light intensity is used in order to calibrate components that are sensitive to light, such as infrared sensors or cameras.

```arduino
int lightIntensity = frontSensor.getLightReading();
```

### GP2D120()
GP2D120 (or GP2Y0A41SK0F) is a SHARP infrared sensor, that is able to measure distances between 5 and 25 centimeters. 

### GP2Y0A02()
GP2Y0A02 is a SHARP infrared sensor, that is able to measure distances between 25 and 120 centimeters.

### GP2Y0A21()
GP2Y0A21 is a SHARP infrared sensor, that is able to measure distances between 12 and 78 centimeters.

All of the SHARP infrared sensors, are used the same way, with the only difference being their constructors. The constructor of a SHARP infrared instance, represents programmatically one of the above SHARP infrared sensors that measures distance. You have to _instantiate_ a SHARP infrared sensor in order to be able to control it. You should do this _before_ your `void setup()` function in order for the instance variable to be globally accessible in your sketch and after the include statements. Don't forget that you can instantiate many sensors, as long as they are on different _analog_ pins.

**Note:** In order to ensure compatibility with the previous iterations of this library, you can also use the alias `Sharp_IR` instead of GP2D120 if you wish, however it is not guaranteed that this convention will remain in the long run.

**Example**
```arduino
#include <Smartcar.h>
#include <Wire.h>

GP2Y0A21 frontIR; //instantiate a GP2Y0A21 sensor
GP2Y0A02 backIR; //instantiate a GP2Y0A02 sensor
GP2D120 sideIR; //instantiate a GP2D120 sensor
//Sharp_IR sideIR; this is equivalent to instantiating a GP2D120 sensor

void setup(){
/* put your setup code here to run once */
}
void loop(){
/* your main loop code here to run repeatedly */
}
```

### void attach(unsigned short IR_pin)
Always use this function **first** in the `void setup()` in order to initialize the infrared sensor and define the _analog_ pin that it will be connected to. Don't forget that you can attach many sensors as long as they are on different _analog_ pins. **Note:** It does not really matter if you use an `int` instead of `unsigned short`, as arguments, as long as you remember that pins are almost always a small natural number.

**Example**

```arduino
#include <Smartcar.h>
#include <Wire.h>

GP2Y0A21 frontIR;
const int IR_pin = A5; //set analog pin 5 to receive infra red's data

void setup(){
  frontIR.attach(IR_pin); //attach infra red sensor to IR_pin
}
```

### unsigned int getDistance()
Get the distance measured by the specific infra red sensor in centimeters. The maximum and minimum distances that the sensor can measure, depends on its model. Particularly, the valid ranges of the supported sensors are:

* **GP2D120** Minimum distance: 5 cm - Maximum distance: 25 cm
* **GP2Y0A02** Minimum distance: 25 cm - Maximum distance: 120 cm
* **GP2Y0A21** Minimum distance: 12 cm - Maximum distance: 78 cm

If a distance is out of range (either too close or too far away) 0 will be returned instead, as an indication of an error. Note that if an object is too close to the sensor, a bad (not representative of the actual distance) value will be returned instead, as due to hardware limitations there is no way for the sensor to tell the difference between objects standing too close to it and objects at a valid distance.

**Example**
```arduino
#include <Wire.h>
#include <Smartcar.h>

GP2D120 sideIR;

void setup(){
  Serial.begin(9600);
  sideIR.attach(A1); //attach the GP2D120 sensor to pin A1

}
void loop(){
    int distance = sideIR.getDistance(); //get distance detected by sideIR
    Serial.println(distance); // print the traveled distance
    delay(200); //run the above every 200 milliseconds
}
```


### unsigned int getMedianDistance(short iterations)
Get the median distance of the last **5** measurements by the specific infrared sensor, in centimeters. Expect a small delay, needed between each measurement, of approximately 15 milliseconds when using this method. This is a simple and handy filter for the infra red sensor measurements.

**Note:** Optionally, you can provide an argument to the method in order to manually set the amount of measurements that will be conducted and from which, the median measurement will be returned. 

**Example**

```arduino
int frontDistance = frontIR.getMedianDistance(); //get the median of the last 5 measurements

int rearDistance = rearIR.getMedianDistance(10); //get the median of the last 10 measurements
```

### Odometer(unsigned int pulsesPerMeter)
The constructor of an Odometer instance, representing programmatically an odometer (speed encoder) sensor that measures motor revolutions and thus an approximation of the traveled distance. You have to _instantiate_ an Odometer in order to be able to read its data. You should do this _before_ your `void setup()` function in order for the instance variable to be globally accessible in your sketch and after the include statements.

The constructor receives an argument defining how many pulses the encoder detects per traveled meter, in order for the sensor to be able to let you know, how much distance the vehicle has traveled. This greatly varies among the various settings, wheels and encoders, so if you do not want to use the default pulses per meter ratio, which is defined in [Odometer.cpp](https://github.com/platisd/smartcar-shield/blob/master/Odometer.cpp] and particularly the Odometer::DEFAULT_PULSES_PER_METER constant, then you should provide it as an argument. If you do not know how to find out that value for your own car, please refer to the [FAQ](FAQ).

**IMPORTANT**
* **You can only instantiate up to two odometers**
* Connect the odometer data line **only** to _interrupt pins_! Find out which those are for your board [here](http://arduino.cc/en/Reference/attachInterrupt).

**Example**

```arduino
#include <Smartcar.h>
#include <Wire.h>

//instantiate two odometers that detect 150 pulses per meter
Odometer encoderLeft(150), encoderRight(150);

void setup(){
/* put your setup code here to run once */
}
void loop(){
/* your main loop code here to run repeatedly */
}
```

### int attach(unsigned short odometerPin)
**Always** use this function in order to initialize the Odometer and define the _interrupt_ pin that it will be connected to. Don't forget that you can attach at most _two_ odometers and that only on *interrupt pins*. If the pin is not a valid, then the function will return `0` to indicate an error, otherwise if everything works as it returns `1`. Find out which are the (external) interrupt enabled pins on your board [here](https://www.arduino.cc/en/Reference/AttachInterrupt). Always use this method in the `setup()` once, before using other methods of the particular object. **Note:** It does not really matter if you use an `int` instead of `unsigned short`, as arguments, as long as you remember that interrupt pins are almost always a small natural number.

**Example**

```arduino
#include <Smartcar.h>
#include <Wire.h>

Odometer encoder;
const int encoderPin = 2; //digital pin 2

void setup(){
    encoder.attach(encoderPin);
    //more code
}
void loop(){
/* your main loop code here to run repeatedly */
}
```

### void begin()
Start measuring distances with the Odometer. Call this function every time you want to initiate the measurement of the traveled distance, may this be in the main `loop()` or more commonly in `setup()`. Remember that you have to first `attach(unsigned short odometerPin)` the Odometer to a _valid_ interrupt pin before you start measuring. If the Odometer is not attached then this function might have unpredictable results. If `begin()` has already been used in the sketch, then it will set the recorded distance back to 0.

**Example**

```arduino
#include <Smartcar.h>
#include <Wire.h>

Odometer encoder;
const int encoderPin = 3; //digital pin 3

void setup(){
    encoder.attach(encoderPin);
    encoder.begin();
}
void loop(){
/* your main loop code here to run repeatedly */
}
```

### unsigned int getDistance()
Get the currently traveled distance, in centimeters, since the beginning of the measurement. In other words *since the _last_* `begin()`. If the Odometer is not attached *or* has been attached to an invalid (non-interrupt) pin, then this function will keep returning `0`. The traveled distance is usually empirically determined, by measuring how many pulses the encoder records after traveling known distances and then coming up with a pulses per centimeter ratio. This, greatly varies among the various settings, wheels and encoders, so if you do not want to use the default pulses per meter ratio, which is defined in [Odometer.cpp](https://github.com/platisd/smartcar-shield/blob/master/Odometer.cpp] and particularly the Odometer::DEFAULT_PULSES_PER_METER constant, then you should provide it as an argument. If you do not know how to find out that value for your own car, please refer to the [FAQ](FAQ).

**Example**

```arduino
#include <Smartcar.h>
#include <Wire.h>

Odometer encoder;
const int encoderPin = 18; //digital pin 18

void setup(){
    Serial.begin(9600);
    encoder.attach(encoderPin);
    encoder.begin(); // begin measurement HERE
}
void loop(){
    int traveledDistance = encoder.getDistance(); //get distance traveled since begin() in setup()
    Serial.println(traveledDistance); // print the traveled distance
    delay(200); //run the above every 200 milliseconds
}
```

### Gyroscope(int offset)
The constructor of a Gyroscope instance, representing programmatically a gyroscope, a sensor that measures angular velocity in X,Y,Z axis and thus an approximation of angular displacement. To put it simply, you can use a gyroscope to determine how much you have rotated. You have to _instantiate_ an Gyroscope in order to be able to read its data. You should do this _before_ your `void setup()` function in order for the instance variable to be globally accessible in your sketch and after the include statements. As an argument, you should provide the gyroscope's offset, which is the average raw value it returns when being still. This value is different for each gyroscope and the default one is set by the Gyroscope::DEFAULT_GYRO_OFFSET constant in [Gyroscope.cpp](https://github.com/platisd/smartcar-shield/blob/master/Odometer.cpp). You should probably determine your own value, using the `calibrate` function and then supplying it as an argument in the above constructor.

**IMPORTANT**
* **You can only instantiate the gyroscope once**.
* Connect the gyroscope **only** only to SDA and SCL pins! Find out which those are for your board [here](http://arduino.cc/en/reference/wire).

**Example**

```arduino
#include <AndroidCar.h>
#include <Servo.h>
#include <Wire.h>

Gyroscope gyro;

void setup(){
/* put your setup code here to run once */
}
void loop(){
/* your main loop code here to run repeatedly */
}
```

### void attach()
Always use this function in order to initialize the gyroscope and establish the connection to it. Don't forget that you can attach attach just _one_ gyroscope and that only on the appropriate pins. Keep in mind that you do not necessarily have to do this during `setup()`. Finally, it is advised that you give it some time to set up the connection and get ready, with a delay of around 1.5 seconds.

**Example**

```arduino
gyro.attach(); //initializes the gyroscope
delay(1500); //wait for it to get ready
```

### void begin()
Initiate a measurement by the Gyroscope. Call this function _every_ time you want to _start_ measuring the angular displacement (rotation) of the Autonomous-car. Remember that you *always* have to first `attach()` the Gyroscope before you start measuring. Generally you should avoid measuring angular displacement over long periods of time, due to errors accumulating in the result, so it is advised to `begin()` every time you want to initiate a measurement.

**Example**

```arduino
#include <AndroidCar.h>
#include <Servo.h>
#include <Wire.h>

Gyroscope gyro;

void setup() {
   gyro.attach(); //initializes the gyroscope
   delay(1500); //wait for it to get ready
   gyro.begin(); //start measuring angular displacement NOW
}

void loop() {
/* your main loop code here to run repeatedly */
}
```

### void update()
**Always** have this function preferably in your main `loop()` or happening frequently, in order to get the latest measurements from the gyroscope.

**Example**

```arduino
#include <AndroidCar.h>
#include <Servo.h>
#include <Wire.h>

Gyroscope gyro;

void setup() {
   gyro.attach(); //initializes the gyroscope
   delay(1500); //wait for it to get ready
   gyro.begin(); //start measuring angular displacement NOW
}

void loop() {
   gyro.update();
}
```

### int getAngularDisplacement()
Get the current angular displacement, in degrees, since the beginning of the measurement. Negative values indicate counter clockwise rotation while positive clockwise. If you have different set up (orientation of gyroscope or different gyroscope model) you will have to adapt accordingly. This method will measure the angular displacement (rotation) since the last `begin()`. If `begin()` has been omitted, you will be receiving `0` as result, regardless of rotation. Keep in mind that the longer time has passed since the last `begin()` the less the accurate the results will be, due to error accumulation. Use `begin()` as often as you must in order to minimize the drift caused from errors. **Always** remember to use `update()` in your main loop along with this method.


**Example**

```arduino
#include <AndroidCar.h>
#include <Servo.h>
#include <Wire.h>

Gyroscope gyro;

void setup() {
   Serial.begin(9600);
   gyro.attach(); //initializes the gyroscope
   delay(1500); //wait for it to get ready
   gyro.begin(); //start measuring angular displacement NOW
}

void loop() {
   gyro.update();
   Serial.println(gyro.getAngularDisplacement());
}
```

### void stop()
Always use this method when you are done with a series of measurements, in order to free system resources. After you have used `stop()`, you need to use `begin()` in order to initiate a new measurement.

**Example**

```arduino
#include <AndroidCar.h>
#include <Servo.h>
#include <Wire.h>

Gyroscope gyro;

void setup() {
    Serial.begin(9600);
    gyro.attach(); //initializes the gyroscope
    delay(1500); //wait for it to get ready
    gyro.begin(); //start measuring angular displacement NOW
}

void loop() {
    delay(20);
    gyro.update();
    Serial.println(gyro.getAngularDisplacement()); //print angular displacement since begin() after approximately 20 milliseconds
    gyro.stop();
    Serial.println(gyro.getAngularDisplacement()); //will print 0 as will the first print out on the next loop
}
```

### Razorboard()
The constructor of a Razorboard that programmatically represents the [Razor 9DOF IMU](https://www.sparkfun.com/products/10736) by Sparkfun. The Razorboard should be running the latest version of Attitude and Heading Reference System, found [here](https://github.com/ptrbrtz/razor-9dof-ahrs). The Razorboard is used to specify the displacement from the North as a compass in order to define how much the car's heading has changed. Due to the placement of the Razorboard on Team Pegasus' vehicle, API components to get the current **yaw** have been devised, which can be very easily modified to get other axis as well. Additionally, the user can get direct access to the Razorboard's output. You have to _instantiate_ an Razorboard, in order to be able to read its data. You should do this _before_ your `void setup()` function in order for the instance variable to be globally accessible in your sketch and after the include statements.

**Example**

```arduino
#include <AndroidCar.h>
#include <Servo.h>
#include <Wire.h>

Razorboard razor;

void setup(){
/* put your setup code here to run once */
}
void loop(){
/* your main loop code here to run repeatedly */
}
```

### void attach(HardwareSerial *razorSerial)
Attach the Razorboard's output to a Serial port on your Arduino. RX from the Razorboard goes to the TX on the Arduino and vice versa. Note that you have to pass _the reference_ to the Serial port you want to utilize, not its value. This method could be very easily modified to accept SoftwareSerial connections instead. You should **always** do this in your `setup()` function, before reading data from the Razorboard.

**Example**

```arduino
#include <AndroidCar.h>
#include <Servo.h>
#include <Wire.h>

Razorboard razor;

void setup(){
  razor.attach(&Serial2); //attaching the Razorboard to the Serial2 port of Arduino Mega
}
void loop(){
/* your main loop code here to run repeatedly */
}
```

### boolean available()
Returns a [boolean](http://www.arduino.cc/en/Reference/BooleanVariables) depending on whether there is incoming data from the Razorboard. It is used the same way as the [standard](http://www.arduino.cc/en/Serial/Available) Arduino `Serial.available()`. It can be used in order to determine _fast_ whether there is an incoming String from the Razorboard.

**Example**
```arduino
if (razor.available()){
//read razorboard's input
}
```

### String readLine()
Returns a string with the first line that is in the incoming buffer, from the Razorboard. This method keeps reading from the buffer until a new line character (\n) is detected and returns everything until then, _without_ the new line character. Note that it will not return the most recent line supplied by the Razorboard, but the "oldest" one which can be found in the buffer. The `readLine()` method will return the first (oldest) line found in the buffer, if there is one, otherwise it will return the string `error`. Therefore it is safe to use without `available()`.

**Example**
```arduino
String razorInput = razor.readLine(); //will return the first (oldest) incoming line from the buffer, if there is one
```

### String readLastLine()
Returns a string with the last (most recent) line that is currently in the incoming buffer, disregarding the previous ones. Works similarly to the `readLine()` with the difference that it will read the most recent incoming line coming from the Razorboard, disregarding the rest, which can be particularly useful in some occasions. This method will return `error` if nothing is incoming, therefore it is safe to use without `available()`.

**Example**
```arduino
String lastRazorInput = razor.readLastLine(); //will return the latest incoming line from the buffer, if there is one
```

### int getHeading()
Parses the _first_ incoming line found in the buffer in order to return the displacement from the North, in the Yaw axis. The output of this method ranges between -180 and 180, with 0 pointing to the North. If there is no incoming line, then `-1000` is returned, therefore it is safe to use without `available()`. Keep in mind that this is not necessarily the most recent heading detected by the Razorboard, but rather the first (oldest) one found in the Serial buffer.

**Example**
```arduino
int heading = razor.getHeading();
if (heading == -1000){
//error, no input detected
}
```

### int getLatestHeading()
Parses the _last_ incoming line found in the buffer in order to return the _current_ displacement from the North, in the Yaw axis. The output of this method ranges between -180 and 180, with 0 pointing to the North. If there is no incoming line, then `-1000` is returned, therefore it is safe to use without `available()`. This method will return the most recent heading measured by the Razorboard and disregard any previous readings, which can be useful in many occasions. If there is no incoming line, then `-1000` is returned, therefore it is safe to use without `available()`.

**Example**
```arduino
int latestHeading = razor.getLatestHeading();
if (latestHeading == -1000){
//error, no input detected
}
```