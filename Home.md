Welcome to the arduino-tlc540 wiki!

First, read the datasheet of the TLC540.

The TLC540 allows you to read up to 11 voltage inputs with 8 bits of resolution. You have something like this:

* INPUT A0: 0 to 255
* INPUT A1: 0 to 255
* and so forth
* INPUT A10: 0 to 255

The Arduino reads a number from 0 to 255 that corresponds to the voltage level at each input.

Here is how to connect:

![](https://github.com/jingls/arduino-tlc540/blob/master/arduino%20connections.png)