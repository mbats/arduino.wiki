If you do not know how to create a new project have a look to the tutorial _[How to create a new project ?](https://github.com/mbats/arduino/wiki/Tutorial-:-How-to-create-a-new-project-%3F)_.

In this tutorial we will see how to define a simple function and reuse it with the Arduino Designer.

# Hardware
In this example we use the [Arduino Uno](http://www.dfrobot.com/index.php?route=product/product&product_id=766#.UwJH744cYyQ) platform and hardware components from the [DFRobot Ardublock kit](http://www.dfrobot.com/index.php?route=product/product&product_id=766#.UwJH744cYyQ).

The hardware is defined as below :

![Function Hardware](https://github.com/mbats/arduino/blob/master/documents/images/Example_Function_Hardware.png?raw=true)

The `DFRduino Uno R3` platform is used, the `white LED` module is connected to the digital pin `11` of the Arduino board. It is important to connect the LED to a PWM digital pin. PWM is a technique for getting an analog-like behavior from a digital output by switching it off and on very fast.

# Sketch

In the sketch, we use the blue and red LEDs as Status modules.

![Function Sketch](https://github.com/mbats/arduino/blob/master/documents/images/Example_Function_Sketch.png?raw=true)

The function must be created thanks to the `New` function tool available in the `Functions` section of the palette. Then to edit the function definition, double click on it. A new editor opens. You can define the parameters of the function thanks to the `xxx Parameter` tools available in the `Functions` palette. To then reference a defined parameter in the sketch, use the `Use Parameter` tool.

![Function Definition](https://github.com/mbats/arduino/blob/master/documents/images/Example_Function_Sketch2.png?raw=true)

Then go back to the `Sketch` representation and define the function parameters using the `Parameter` tool.

A function can be reused just by selecting the `Use` tool available in the `Functions` section. This tool opens a wizard proposing all the defined functions.

# Upload
Finally, click on the `Upload` button from the toolbar to upload the code to the Arduino board.

The source of this example are available in :
[https://github.com/mbats/arduino/tree/master/examples/fr.obeo.dsl.arduino.examples.functions](https://github.com/mbats/arduino/tree/master/examples/fr.obeo.dsl.arduino.examples.functions)