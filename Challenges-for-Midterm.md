## Original Project Intent

In my original proposal for the midterm involved additionally having reaction motors to counteract any force applied to the system. While this ultimately did not make it into the final system, the linear response I was going to apply to it can be found in the way the LEDs react to the acceleration of the system.

## Logistical Issues

It took me longer than expected to get interfacing with the MPU6050. I had not considered in my initial ordering of parts that I was going to need a motor driver chip to drive the reaction wheels for the system. By the time I got to implementing that aspect of the project, I ordered the chip immediately, but it did not make it to me in time to implement the motors into the system, even though it would have been fairly easy at that point.

The chip that was to be implemented was the L293D High current Half-H driver IC. This was necessary to provide the required current to the motors that the arduino cannot produce itself without overdrawing and burning out.

As a result of this logistical failure, the full implementation of the project was not able to be completed in time.