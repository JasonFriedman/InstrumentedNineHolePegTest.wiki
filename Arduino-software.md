The arduino software for running the test can be found [here](https://github.com/JasonFriedman/InstrumentedNineHolePegTest/tree/master/nhpt)

After uploading it, to test the setup, you can use the serial monitor (make sure the baud rate is set to 115200, no line ending)

If you press 1, if will start streaming the data (press 0 to stop)
If you press 2, it will provide data only when you ask (by pressing s)

The first character will be a P, followed by 21 numbers separated by commas, e.g.

P0043,0040,0040,0040,0039,0051,0039,0056,0038,0046,0036,0058,0040,0050,0037,0050,0049,0063,0997,1004,0993

Each number always takes four characters (padded with zeros when necessary). The numbers are the analog outputs (from the infrared diodes)

The first number is hole 1 (upper left), top sensor
The second number is hole 1 (upper left), bottom sensor
The third number is hole 2 (upper middle), top sensor
etc.
The last 3 sensors are the container

For the holes, small numbers (close to zero) mean there is no peg
Higher numbers (close to 1023) mean the peg has been inserted

For the contained, changes in numbers mean there is movement in the container

