# uCModules

uCModules is an Arduino library for accomplishing common tasks on microcontrollers.  It is C++ code and is easy to port to other platforms, and has been tested on the 328p and Teensy 3.1.

Use the sidebar to navigate the pages of this wiki.

### Index and wiki status:

* [Circular Buffer](https://github.com/marshalltaylorSFE/uCModules/wiki/Circular-Buffer) -- To do
* [Flag Messenger](https://github.com/marshalltaylorSFE/uCModules/wiki/Flag-Messenger) -- To do
* [Time and scheduling](https://github.com/marshalltaylorSFE/uCModules/wiki/Timers) -- To do
* The panel system:
  * [Usage and Component Reference](https://github.com/marshalltaylorSFE/uCModules/wiki/Panel-Component-Reference)
  * [Class Diagrams](https://github.com/marshalltaylorSFE/uCModules/wiki/Panel-Component-Class-Diagrams)
* [Release Information](https://github.com/marshalltaylorSFE/uCModules/wiki/Release-Information) -- To do

## Things you'll find in the uCModules Library

* A flag class that can message between nested class objects.
* Periodic timers that won't drift apart, for scheduling code. (16 and 32 bit)
* A circular buffer template.
* A simple count/threshold-hit counter.
* A system for dealing with real components like knobs, switches, and LEDs.
  * Formed with container for panel components, and a container for panel logic and operation.
  * Abstracted component logic.
  * Abstracted hardware layer.
  * Extendable from the user project space.

## Examples

The best way to get started is to try the examples on an UNO.  Some of the subtle benefits are lost on such simple examples, but it is recommended to read the example code in conjunction with this wiki.

* Panel Components:
  * **ButtonBlinker** - Demonstration of 1 button and 1 led, with state machine.
  * **Knob** - Demonstration of 1 Windowed10BitKnob with default settings.
  * **SixKnobs** - Knobs on A0 through A5. A1 and A2 control window size and samples averaged.
  * **PanelTemplate** - Does nothing, starting place for projects.
* Utilities:
  * **flagMessagingNested** - Shows how to use the flagMessaging to communicate between classes.  Grounding pin 7 flags an inner class with a MessagingFlag object, which then changes state and communicates back to the outer class through another MessagingFlag object.
  * **timerModule32Example** - Example XORing 3 timers on the LED pin using uS counts with 32 bit counters
  * **timerModule32Template** - Same as example sketch with only a single timer, debugTimer, at 1 second
  * **timerModuleExample** - Example XORing 3 timers on the LED pin using mS counts with 16 bit counters
  * **timerModuleTemplate** - Same as example sketch with only a single timer, debugTimer, at 1 second
* Full systems: (Beta only)
  * **LightMeter** - Extends PanelComponents and HardwareInterfaces, includes TeensyView, Encoder, and TSL2561.
