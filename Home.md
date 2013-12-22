Bounce
=====================

Bounce is a debouncing (http://en.wikipedia.org/wiki/Debounce#Contact_bounce) library forfor Arduino (http://arduino.cc) or Wiring http://(wiring.org.co) by Thomas Ouellet Fredericks with contributions from: Eric Lowry, Jim Schimpf and Tom Harkaway.


Download, install and import
====================

Put the Bounce folder in your Arduino or Wiring "libraries".  To identify this location open "menubar-> File -> Preferences". 

Select "menubar -> Sketch -> Import Library -> Bounce"  to import the library to your sketch. An "#include Bounce.h" line will appear  at the top of your Sketch.

Methods
====================

## Bounce()

Instantiates a Bounce object.

## void interval(unsigned long interval) 

Sets the debounce time in milliseconds.

## void attach(int interval) 

Sets the pin and matches the internal state to that of the pin. Only attach the pin once you have done setting the pin up (for example setting an internal pull-up).

## int update()

Because Bounce does not use interrupts, you have to "update" the object before reading its value and it has to be done as often as possible ( that means to include it in your loop() ). The update() method updates the object and returns true (1) if the pin state changed. False (0) if not.

## int read()
Reads the updated pin state.


