If you do not know how to create a new project have a look to the tutorial _[How to create a new project ?](https://github.com/mbats/arduino/wiki/Tutorial-:-How-to-create-a-new-project-%3F)_.

In this tutorial we will see how to create a blinking LED with the Arduino Designer.

# Hardware
In this example we use the [Arduino Uno](http://www.dfrobot.com/index.php?route=product/product&product_id=766#.UwJH744cYyQ) platform and hardware components from the [DFRobot Ardublock kit](http://www.dfrobot.com/index.php?route=product/product&product_id=766#.UwJH744cYyQ).

The hardware is defined as below :

![Blinking LED Hardware](https://github.com/mbats/arduino/blob/master/documents/images/Example_Blinking_LED_Hardware.png?raw=true)

The `DFRduino Uno R3` platform is used and the `blue LED` module is connected to the pin `13` of the Arduino board.

# Sketch

For the sketch, blinking an LED means : 
* wait a certain `delay`
* set the blue LED to `ON`
* wait again
* set the blue LED to `OFF`
* loop...

![Blinking LED Sketch](https://github.com/mbats/arduino/blob/master/documents/images/Example_Blinking_LED_Sketch.png?raw=true)

# Upload
Finally, click on the `Upload` button from the toolbar to upload the code to the Arduino board.


The source of this example are available in: [https://github.com/mbats/arduino/tree/master/examples/fr.obeo.dsl.arduino.examples.helloworld](https://github.com/mbats/arduino/tree/master/examples/fr.obeo.dsl.arduino.examples.helloworld)