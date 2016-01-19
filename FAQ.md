## Contents

* [How does the cruise control work?](#how-does-the-cruise-control-work)
* [How can I optimize the PID algorithm of the cruise control?](#how-can-i-optimize-the-pid-controller-algorithm-of-the-cruise-control)
* [How do I calibrate the gyroscope?](#how-do-i-calibrate-the-gyroscope)
* [How do I calibrate the speed encoders?](#how-do-i-calibrate-the-speed-encoders)
* [How do I use an existing class with a less complicated name?](#how-do-i-use-an-existing-class-with-a-less-complicated-name)
* [How can I add a new sensor in the library?](#how-can-i-add-a-new-sensor-in-the-library)
* [Where can I buy an already assembled shield and car?](#where-can-i-buy-an-already-assembled-shield-and-car)
* [Why does the \<X\> sensor not work?](#why-does-the-x-sensor-not-work)
* [How can I use this library with a servo motor and an ESC?](#how-can-i-use-this-library-with-a-servo-motor-and-an-esc)

***

### How does the cruise control work?
In cruise control mode, the vehicle attempts to move at a stable speed, regardless of various external disturbances. External disturbances could include the floor's friction, the weight of the car, the voltage battery drops etc. It is essential, if the user wants to make sure that the car will move at a specific speed, regardless of those factors. The algorithm utilized in order to achieve that is called [PID controller](http://www.csimn.com/CSI_pages/PIDforDummies.html). Nevertheless, the fact that the car _attempts_ to maintain its speed, does not necessarily mean that it actually accomplishes that and particularly in an efficient manner.

For maximum performance, a user should optimize their PID controller, using the Kp, Ki and Kd variables as arguments in the [enableCruiseControl](API-documentation#void-enablecruisecontrolfloat-kp-float-ki-float-kd-unsigned-short-frequency) method, as well as the frequency that the controller will be accessed.

### How can I optimize the PID controller algorithm of the cruise control?
To put it very simply, you optimize or _tune_ a PID controller by changing the Kp, Ki and Kd values and observing its behavior/output. If the oscillations in the output in its effort to reach the desired outcome are nominal and if the controller reaches the desired state fast enough, then you have a well tuned PID controller.

There are many ways to do that, but for reference you can have a look at the [Ziegler-Nichols method](https://en.wikipedia.org/wiki/Ziegler%E2%80%93Nichols_method). Alternatively, you can have look at some more empirical and practical approaches here: [What are good strategies for tuning PID loops?](http://robotics.stackexchange.com/questions/167/what-are-good-strategies-for-tuning-pid-loops)
### How do I calibrate the gyroscope?
The gyroscope, even at its idle state (when it is being still), produces an output, which usually varies between a range. This noise can affect the stability of our readings, if not taken into consideration during the calculations from which we derive the angular displacement. Therefore, we need to define an [offset](../blob/master/src/Gyroscope.cpp#L12) (as well as a [threshold](https://github.com/platisd/smartcar_shield/blob/master/src/Gyroscope.cpp#L15)) in order to filter out this invalid measurements. As you should not expect the offset value to be valid for your own gyroscope, you should run the sketch found under **Examples → sensors → gyroscope →** [gyroscopeCallibration](../blob/master/examples/sensors/gyroscope/gyroscopeCalibration/gyroscopeCalibration.ino) while having the vehicle still and the serial monitor open. If ran successfully, you will get a value that represents the offset for your specific gyroscope and you can use it from that point and onward in the gyroscope's [constructor](API-documentation#gyroscopeint-offset).
### How do I calibrate the speed encoders?
### How do I use an existing class with a less complicated name?
### How can I add a new sensor in the library?
### Where can I buy an already assembled shield and car?
### Why does the \<X\> sensor not work?
### How can I use this library with a servo motor and an ESC?