The data is received from the arduino using a standard serial protocol, as described in the previous part.

So any software that receives serial can be used, e.g. on Windows you can use [Putty](https://www.putty.org/)

In can also be received using software written in e.g. Matlab or python. An example using Matlab for testing the setup is provided: [readdatagui](/JasonFriedman/InstrumentedNineHolePegTest/blob/master/matlab/readdatagui.m).

This software provides a screen that looks like this:

![Sample of the gui in matlab for testing the device](/JasonFriedman/InstrumentedNineHolePegTest/blob/master/images/readdatagui.png)

To use the software, select the appropriate serial port, and click connect (the same port as used in the Arduino software). You may need to close the serial monitor in Arduino in order for the Matlab program to connect (and vice versa)

The sensors in each of the holes are shown, as well as in the container. The radio buttons should light up when the peg is placed in the holes. The sensitivity (i.e. which value from the analog pins determines that a peg is placed in the hole) can be changed, as can the sensitivity of the container.

Note that this software is for testing the setup, and does not record any data.

A sample program for recording is provided here: : [testArduino](/JasonFriedman/InstrumentedNineHolePegTest/blob/master/matlab/testArduino.m). Note that this programs requires that you first install the [RepeatedMeausures](/JasonFriedman/RepeatedMeasures/) software