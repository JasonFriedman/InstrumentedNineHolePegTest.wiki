# Step 1: Obtain / 3D print the necessary parts:

[Bill of materials](https://github.com/JasonFriedman/InstrumentedNineHolePegTest/blob/master/Bill.Of.Materials.csv)

Additional tools needed:
* Hot glue
* Soldering iron
* Crimper (optional)
* Hot air device (optional)

# Step 2: Connect the LEDs and diodes

In each of the nine holes in the top piece of the case, there is room for two sets of LEDs / diodes (which should be placed opposite each other). It is important that they face one another. I used hot glue to keep them in place (it is better to first connect the wires, then glue them into place).

For each set of five LEDs, cut a piece of rainbow wire, and join the rainbow wire to the ribbon crimp connector (you just push the two pieces together, no need for a crimper or solder). 

At the other end, attach one LED piece per two wires, starting with the anode (long leg) attaching to the red wire, and the cathode (small leg)  attaching to the brown wire. Continue this pattern for each corresponding sequential pair of wires, starting with brown, followed by red, orange, yellow, green, blue, purple, grey, white. To connect the wires to the LEDs, a female du pont connector can be used (either solder it or use a crimper).

The LEDs should be connected in order. First the top hole then the bottom hole of the first location (top left), then following in order (left to right, then top to bottom) - this will be 18 LEDs. Three additional LEDs (19,20 and 21) should be attached to the container. The last LED (number 21) should just be connected to two wires, not to a connector.

A similar procedure should be performed for the diodes. Diode 21 should also just be connected to a wire. It is a good idea to label them well! (I put a little tipex on the connectors, and then wrote the numbers / type).

# Step 3: Wire up the arduino

See the [fritzing](https://github.com/JasonFriedman/InstrumentedNineHolePegTest/blob/master/NHPT.fzz?raw=true) diagram for details on how to wire up the arduino, also listed below.

![wiring diagram from fritzing](/JasonFriedman/InstrumentedNineHolePegTest/blob/master/images/NHPT_bb.png?raw=true)

The common ground can be made from the breakaway headers - solder together all the pins

For the analog pins (A0-15), you need to connect two wires to the pin, as noted below: Take a male crimp pin, and connect to it the appropriate wire AND one end of a 3.3kΩ resistor. Add heat shrink wrap to cover the resistor (and shrink-heat it using hot air or soldering iron). At the other end of the resistor, solder or crimp another male crimp pin. Connect the side with the two connections to the analog pin, and the other end of the resistor to the appropriate digital pin (see the table). On the other end of the wires, connect female crimp pins, to connect to the appropriate pins on the shrouded header.

To wire the LEDs to the arduino, use female-male jumper cables.
Use female to female jumper cables to make the connections from the LEDs / diodes to the common ground.

|Arduino pin|Connect location|
|---|---|
|5V |VCC (multiplexer)|
|GND|Common ground|
|A0|Pin 7 via 3.3kΩ AND Diode Shrouded header 1, pin 1|
|A1|Pin 6 via 3.3kΩ AND Diode Shrouded header 1, pin 3|
|A2|Pin 5 via 3.3kΩ AND Diode Shrouded header 1, pin 5|
|A3|Pin 4 via 3.3kΩ AND Diode Shrouded header 1, pin 7|
|A4|Pin 3 via 3.3kΩ AND Diode Shrouded header 1, pin 9|
|A5|Pin 14 via 3.3kΩ AND DiodeShrouded header 2, pin 1|
|A6|Pin 15 via 3.3kΩ AND Diode Shrouded header 2, pin 3|
|A7|Pin 16 via 3.3kΩ AND Diode Shrouded header 2, pin 5|
|A8|Pin 17 via 3.3kΩ AND Diode Shrouded header 2, pin 7|
|A9|Pin 18 via 3.3kΩ AND Diode Shrouded header 2, pin 9|
|A10|Pin 19 via 3.3kΩ AND Diode Shrouded header 3, pin 1|
|A11|Pin 20 via 3.3kΩ AND Diode Shrouded header 3, pin 3|
|A12|Pin 21 via 3.3kΩ AND Diode Shrouded header 3, pin 4|
|A13|Pin 36 via 3.3kΩ AND Diode Shrouded header 3, pin 7|
|A14|Pin 38 via 3.3kΩ AND Diode Shrouded header 3, pin 9|
|A15|Pin 40 via 3.3kΩ AND Multiplexer SIG|
|25|LED shrouded header 1, pin 1|
|27|LED shrouded header 1, pin 9|
|29|LED shrouded header 2, pin 7|
|31|LED shrouded header 3, pin 5|
|33|LED shrouded header 4, pin 3|
|35|Led 21 anode|
|37| Multiplexer S0 |
|39| Multiplexer S1 |
|41| Multiplexer S2 |
|43| Multiplexer S3 |

|Multiplexer pin|Connect location|
|---|---|
|EN|Common ground|
|GND|Common ground|
|C0|Diode Shrouded header 4, pin 1|
|C1|Diode Shrouded header 4, pin 3|
|C2|Diode Shrouded header 4, pin 5|
|C3|Diode Shrouded header 4, pin 7|
|C4|Diode Shrouded header 4, pin 9|
|C5|Diode 21 anode|

And the other connections. Note that for the diodes, the ANODE should be
connected to ground, not the cathode (as for the LEDs)

|Side 1|Side 2|
|---|---|
|Led 21 cathode|via 330Ω to common ground|
|Diode 21 anode|common ground|
|LED shrouded header 1, pin 2|LED shrouded header 1, pin 3|
|LED shrouded header 1, pin 4|LED shrouded header 1, pin 5|
|LED shrouded header 1, pin 6|LED shrouded header 1, pin 7|
|LED shrouded header 1, pin 8|common ground|
|LED shrouded header 1, pin 10|LED shrouded header 2, pin 1|
|LED shrouded header 2, pin 2|LED shrouded header 2, pin 3|
|LED shrouded header 2, pin 4|LED shrouded header 2, pin 5|
|LED shrouded header 2, pin 6|common ground|
|LED shrouded header 2, pin 8|LED shrouded header 2, pin 9|
|LED shrouded header 2, pin 10|LED shrouded header 3, pin 1|
|LED shrouded header 3, pin 2|LED shrouded header 3, pin 3|
|LED shrouded header 3, pin 4|common ground|
|LED shrouded header 3, pin 6|LED shrouded header 3, pin 7|
|LED shrouded header 3, pin 8|LED shrouded header 3, pin 9|
|LED shrouded header 3, pin 10|LED shrouded header 4, pin 1|
|LED shrouded header 4, pin 2|common ground|
|LED shrouded header 4, pin 4|LED shrouded header 4, pin 5|
|LED shrouded header 4, pin 6|LED shrouded header 4, pin 7|
|LED shrouded header 4, pin 8|LED shrouded header 4, pin 9|
|diode shrouded header 1, pin 2|common ground|
|diode shrouded header 1, pin 4|common ground|
|diode shrouded header 1, pin 6|common ground|
|diode shrouded header 1, pin 8|common ground|
|diode shrouded header 1, pin 10|common ground|
|diode shrouded header 2, pin 2|common ground|
|diode shrouded header 2, pin 4|common ground|
|diode shrouded header 2, pin 6|common ground|
|diode shrouded header 2, pin 8|common ground|
|diode shrouded header 2, pin 10|common ground|
|diode shrouded header 3, pin 2|common ground|
|diode shrouded header 3, pin 4|common ground|
|diode shrouded header 3, pin 6|common ground|
|diode shrouded header 3, pin 8|common ground|
|diode shrouded header 3, pin 10|common ground|
|diode shrouded header 4, pin 2|common ground|
|diode shrouded header 4, pin 4|common ground|
|diode shrouded header 4, pin 6|common ground|
|diode shrouded header 4, pin 8|common ground|
|diode shrouded header 4, pin 10|common ground|

# Step 3: Place the pieces in the case 
![3D printed Base of the NHPT case](/JasonFriedman/InstrumentedNineHolePegTest/blob/master/images/base.png)

* 	A: Arduino Board
*	B: Channel Analog Multiplier
*	D: SD Card (not currently used)
*	G: Male Connectors for the LEDs / diodes


