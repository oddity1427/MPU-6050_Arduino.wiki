In order to assemble the circuit, you need to first need to prepare the hardware. Basic soldering equipment and proficiency is assumed, though nothing is especially difficult for the purposes of the Project.

## Arduino

<img src="http://img05.deviantart.net/8f5c/i/2015/233/1/a/_arduino_r___like_pro_mini_pinout_diagram_by_adlerweb-d96h91k.png" width="400">

Arduino Pro Mini Pinout and function

The main thing you need to do to get the arduino ready is to solder pin headers to the board. Because we will ultimately be plugging the arduino into a breadboard, the best way to do this is to start with the side rows of pins. Put the pin headers into the breadboard to hold hem in place, and place the arduino over so that the headers fit into the pin holes on the arduino, and so that the arduino has the pins sticking out of the bottom if it. Solder all of the headers to their pins. The next thing to solder on is the pin headers for the ftdi programming chip. I used right angle male pin headers for this, but straight ones will work as well. Solder this smaller pin header section onto the corresponding holes on the short edge of the board such that the pins are sticking out on top of the arduino board, opposite the side pin headers. The last thing to add to the board is the female pin headers for the A4 and A5 pins, on the interior of the board. Because we will need to plug wires into these to use the I2C functionality of the arduino, solder these headers on the top of the board.

## MPU-6050

The MPU 6050 is relatively easier to prepare. Just solder pin headers to the bottom of the chip so you can plug it into a breadboard.

## FTDI Breakout Chip

Depending on the particular FTDI chip that you bought, you may or may not actually need to do this. If you bought a chip that has a default logic level of 3.3V, you are good to go. The one I had was natively a 5V chip, so I had to convert it into a 3.3V chip. This was a fairly easy, if delicate operation for my chip. Check compatibility and individual instructions for whatever chip you have. For mine, I just needed to cut a trace on the back of the board, and connect two pads with solder to change mine over.
