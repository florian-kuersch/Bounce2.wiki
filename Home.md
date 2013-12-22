Bounce Library For Arduino
=====================

Debouncing library for Arduino or Wiring by Thomas Ouellet Fredericks with contributions from: Eric Lowry, 
Jim Schimpf and Tom Harkaway

Description
====================

Bounce is a library for Arduino (http://arduino.cc) or Wiring http://(wiring.org.co). It debounces digital inputs (http://en.wikipedia.org/wiki/Debounce#Contact_bounce).


Download, install and import
====================

Put the Bounce folder in your Arduino or Wiring "libraries".  To identify this location open "menubar-> File -> Preferences". 

In the IDE, select "menubar -> Sketch -> Import Library -> Bounce"  to import the library to your sketch. An "#include Bounce.h" line will appear  at the top of your Sketch.

Methods
====================

## Bounce()

Instantiates a Bounce object.

## int update()

Because Bounce does not use interrupts, you have to "update" the object before reading its value and it has to be done as often as possible ( that means to include it in your loop() ). The update() method updates the object and returns true (1) if the pin state changed. False (0) if not.

## void interval(unsigned long interval) 

Sets the debounce time in milliseconds.

## void attach(int interval) 

Sets the pin and matches the internal state to that of the pin.

## int read()
Reads the updated pin state.


