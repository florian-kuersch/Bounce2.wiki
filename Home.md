BOUNCE 2
=====================

Bounce is a debouncing (http://en.wikipedia.org/wiki/Debounce#Contact_bounce) library for Arduino (http://arduino.cc) or Wiring (http://wiring.org.co) by Thomas Ouellet Fredericks with contributions from: Eric Lowry, Jim Schimpf, Tom Harkaway and Florian Kuersch.


INSTALL AND IMPORT
====================

Put the "Bounce 2" folder in your Arduino or Wiring "libraries".  To identify this location open "menubar-> File -> Preferences". 

Select "menubar -> Sketch -> Import Library -> Bounce2"  to import the library to your sketch. An "#include Bounce2.h" line will appear  at the top of your Sketch.

METHODS
====================

## Basic Usage

### Bounce()

Instantiates a Bounce object.

### void interval(unsigned long interval) 

Sets the debounce time in milliseconds.

### void attach(int pin) 

Sets the pin and matches the internal state to that of the pin. Only attach the pin once you have done setting the pin up (for example setting an internal pull-up).

### int update()

Because Bounce does not use interrupts, you have to "update" the object before reading its value and it has to be done as often as possible (that means to include it in your loop()). The update() method updates the object and returns true (1) if the pin state changed. False (0) if not. Only call update() once per loop().

### int read()

Reads the updated pin state.

### bool fell()

Returns whether the state went from HIGH to LOW in the last update() call.

### bool rose()

Returns whether the state went from LOW to HIGH in the last update() call.


## External Input (advanced)

There are two more methods: init() and another update() method. These are useful if you don't want to debounce a pin but instead debounce for example a value you got from another device (I2C, SPI) or calculated your own. Using this methods instead of the attach() and the general update() method, this library will never read any pin.

### void init(bool initialState)

Sets the internal state to the given state. Use this method instead of the attach() method if you provide the new value on every update() (see next method).

### bool update(bool currentState)

Like update(), but doesn't read any pin. The new (current) state is provided by the caller. Initialize the object by calling init(), don't use attach().

DEBOUNCE ALGORITHMS 
====================

## Stable interval

By default, the Bounce library uses a stable interval to process the debouncing. This is simpler to understand and can cancel unwanted noise.

![](https://raw.github.com/thomasfredericks/Bounce-Arduino-Wiring/master/BouncySwitch_stable.png)

## Lock-out interval

By defining "#define BOUNCE_LOCK-OUT" in "Bounce.h" you can activate the alternative debouncing method. This method is a lot more responsive, but does not cancel noise.

![](https://raw.github.com/thomasfredericks/Bounce-Arduino-Wiring/master/BouncySwitch_lockout.png)

Examples
========

## Basic Usage
```arduino
/*
 Basic usage example for the Bounce2 library
 
 This example demonstrates the basic use of the Bounce2 library. It reads a
 digital input on pin 2 and prints the results to the serial monitor.

 The circuit:
 * Momentary switch attached from pin 2 to ground
 * Built-in LED on pin 13

 For minimum hardware requirements it uses the pinMode INPUT_PULLUP
 as explained in the InputPullupSerial example:
 http://arduino.cc/en/Tutorial/InputPullupSerial
 
 This example code is in the public domain.
 
 */

#include <Bounce2.h>
 
Bounce bouncer = Bounce();

void setup() {
  // start serial connection
  Serial.begin(9600);
  
  // configure the output LED
  pinMode(13, OUTPUT);
  
  // configure pin 2 as an input and enable the internal pull-up resistor
  pinMode(2, INPUT_PULLUP);
  
  // After setting up the button, setup the object
  bouncer.attach(2);    // attach pin 2 to the Bounce object
  bouncer.interval(5);  // set the debounce time to 5 ms
}

void loop() {
  // update the bouncer
  bool changed = bouncer.update();
  
  // read the current debounced state
  int current_state = bouncer.read();
  
  // Set the LED
  // Keep in mind the pushbutton's logic is inverted. Read the
  // InputPullupSerial example if you want to know more about that.
  if(current_state == HIGH) {
    digitalWrite(13, LOW);
  } else {
    digitalWrite(13, HIGH);
  }
   
  // print out the state if it changed
  if(changed) {
    Serial.print("bouncer changed to ");
    Serial.println(current_state == HIGH ? "HIGH" : "LOW");
  }

  // demonstrate the rose() and fell() methods  
  if(bouncer.rose()) {
    Serial.println("bouncer rose");
  }
  if(bouncer.fell()) {
    Serial.println("bouncer fell");
  }
}
```

## External Input
```arduino
/*
 External input example for the Bounce2 library
 
 This example demonstrates the advanced usage of the Bounce2 library. It reads
 an analog input from a potentiometer on pin A0. It then turns a LED on
 (pin 13) if the potentiometer is in the middle position for longer than
 3 seconds (the read value is between 312 and 712). The current values can
 be watched on the serial monitor.
 
 Why do you need this? Here's an example:
 Imagine this potentiometer (or another analog sensor) is attached to a door.
 You want to detect whether the door is kept closed. If you increase the debounce 
 time to maybe 10 seconds, everyone can pass the door without the debounced state 
 being changed. But if the door stands open for more than 10 seconds, the LED (or 
 an alarm) would be turned on.

 The circuit:
 * Potentiometer (10k):
   * center pin connected to pin A0
   * outside pins attached to +5V and ground
 * Built-in LED on pin 13
 
 Try the AnalogReadSerial example first if you don't know how a
 potentiometer works:
 http://arduino.cc/en/Tutorial/AnalogReadSerial
 
 This example code is in the public domain.
 
 */

#include <Bounce2.h>
 
Bounce bouncer = Bounce();

// helper function for checking whether the potentiometer
// is in the middle position
bool potentiometer_is_centered() {
  // read the analog value from pin A0
  int sensorValue = analogRead(A0);
  
  // return whether the value is between 312 and 712
  return sensorValue > 312 && sensorValue < 712;
}

void setup() {
  // start serial connection
  Serial.begin(9600);
  
  // configure the output LED
  pinMode(13, OUTPUT);
    
  // setup the Bounce object
  bool is_centered = potentiometer_is_centered();
  bouncer.init(is_centered);  // initialize with the current value
  bouncer.interval(3000);  // set the debounce time to 3000 ms (= 3 s)
}

void loop() {
  // determine the current state
  bool is_centered = potentiometer_is_centered();
  
  // update the bouncer
  bouncer.update(is_centered);
  
  // read the current debounced state
  int current_state = bouncer.read();

  // set the LED to the debounced state
  digitalWrite(13, current_state);
  
  // print the raw value
  // notice: this could differ from the value processed in potentiometer_is_centered()
  Serial.print("value: ");
  Serial.print(analogRead(A0));
  
  // print the current state
  Serial.print("\tis centered: ");
  Serial.print(is_centered ? "yes" : "no ");
  
  // print the debounced state
  Serial.print("\tdebounced: ");
  Serial.println(current_state == HIGH ? "yes" : "no ");
  
  delay(10);  // delay in between reads for stability
}
```
