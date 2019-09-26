# Step 1: Obtain / 3D print the necessary parts:

[Bill of materials](https://github.com/JasonFriedman/InstrumentedNineHolePegTest/blob/master/Bill.Of.Materials.csv)

Additional tools needed:
* Hot glue
* Soldering iron
* Crimper (optional)

# Step 2: Connect the LEDs and diodes

In each of the nine holes in the top piece of the case, there is room for two sets of LEDs / diodes (which should be placed opposite each other). It is important that they face one another. I used hot glue to keep them in place (it is better to first connect the wires, then glue them into place).

For each set of five LEDs, cut a piece of rainbow wire, and join the rainbow wire to the ribbon crimp connector (you just push the two pieces together, no need for a crimper or solder). 

At the other end, attach one LED piece per two wires, starting with the anode (long leg) attaching to the red wire, and the cathode (small leg)  attaching to the brown wire. Continue this pattern for each corresponding sequential pair of wires, starting with brown, followed by red, orange, yellow, green, blue, purple, grey, white. To connect the wires to the LEDs, a female du pont connector can be used (either solder it or use a crimper).

The LEDs should be connected in order. First the top hole then the bottom hole of the first location (top left), then following in order (left to right, then top to bottom) - this will be 18 LEDs. Three additional LEDs (19,20 and 21) should be attached to the container. The last LED (number 21) should just be connected to two wires, not to a connector.

A similar procedure should be performed for the diodes. Diode 21 should also just be connected to a wire. It is a good idea to label them well! (I put a little tipex on the connectors, and then wrote the numbers / type).

# Step 3: Wire up the arduino

See the fritzing diagram for details on how to wire up the arduino, also listed below.

The common ground can be made from the breakaway headers - solder together all the pins

|Arduino pin|Connect location|
|---|---|
|5V |VCC (multiplexer)|
|GND|Common ground|
|A0| |
|A0| |
|A0| |
|A0| |
|A0| |
|A0| |
|A0| |


# Step 3: Place the pieces in the case 
![3D printed Base of the NHPT case](/JasonFriedman/InstrumentedNineHolePegTest/blob/master/images/base.png)

* 	A: Arduino Board
*	B: Channel Analog Multiplier
*	D: SD Card (not currently used)
*	G: Male Connectors for the LEDs / diodes


