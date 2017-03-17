## MPU 6050
<img src="http://1.bp.blogspot.com/-VD4tnn3Towo/UnkvTpt2WvI/AAAAAAAAA2o/0Aa5WlIVXn8/s1600/mpu-6050.jpg" width="250">

The chip that I decided to use for my project was the MPU_6050. This chip combines accelerometer and gyroscope functionality into one tiny package. The specific breakout board that I used was the Adafruit variant, that just let me use the chip without having to deal with the SMD connections of the package itself. The breakout board was fairly [cheap](https://smile.amazon.com/MPU-6050-Module-Gyroscope-Accelerometer-Arduino/dp/B01LZ46PDK/ref=sr_1_1?ie=UTF8&qid=1489717786&sr=8-1-spons&keywords=mpu+6050&psc=1). While It can definitely be found elsewhere for a better price, it is still pretty cheap at under $7.00 shipped for all of the functionality that you get.

Features of the chip are from the [datasheet](https://www.invensense.com/wp-content/uploads/2015/02/MPU-6000-Datasheet1.pdf):

* powered by 2.3 - 3.4 Volts
* 16 bit ADCs to convert signal to digital reading
* 3-Axis accelerometer with selectable range of plus/minus 2, 4, 8, 16 g
* 3-Axis MEMS gyroscope with selectable range of plus/minus 250, 500, 1000, 2000 degrees per second
* I2C Interface, can act as master to up to 4 other I2C devices
* Integrated motion processiing software
* Digital temperature sensor

For the purposes of this project I used the chip to read the raw acceleration values through the I2C interface. There is a buffer system built into the chip that allows for internal motion calculations to be done, but much of this is hard to access due to intentional lack of information published by the manufacturers of the chip. Instead I used it to read out the raw values to the arduino to interpret. The 3.3v operating voltage of the chip informed much of the design of the system I used, in order to accommodate the MPU-6050.


