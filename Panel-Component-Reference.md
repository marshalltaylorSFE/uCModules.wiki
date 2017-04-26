## Concepts

All components have a `setHardware(...)` function that is used to give a hardware interface object to a component.  

Hardware objects take a form that should match the type of component they are given to (give a digital input object to a button and not an LED) and can be constructed right inside the `setHardware` call using `new`.

If implementing new hardware interfaces, look into the /src/HardwareInterfaces.h and /src/HardwareInterfaces.cpp, and copy the ones from there.

Components are expected to be used within a custom `Panel` object which uses an internal linked list to keep track of components and periodicly update them in bulk.

The user's implementation exists in a class that inherits `Panel` to gain the functions `add(...)` and `freshenComponents( msTicksDelta )`.

To use the system as intended,
* put components in as members of a class that inherits `Panel`
* Within the constructor,
  * call each component's `setHardware(...)` function and apply settings to the components themselves if desired.
  * call the panel's `add(...)` for each component.
* Supply user code that accesses the components from the custom panel class.
* Periodically call `freshenComponents( msTicksDelta )` and pass the number of milliseconds since the last time it was called.

The component descriptions below summarize how to use the specific implementations of the common functions.

## Functions

### Button

`void setHardware( GenericHardwareDescription * input, bool invertInput );`

* Pass hardware object that defines the hardware interface.
  * myButton.setHardware(new ArduinoDigitalIn( PIN_NAME ), INVERSION_STATE );

`bool hasFreshData( void );`
* void freshen( uint16_t msTickDelta );
* buttonState_t getState( void );
* uint8_t serviceRisingEdge( void );
* uint8_t serviceFallingEdge( void );
* uint8_t serviceHoldRisingEdge( void );
* uint8_t serviceHoldFallingEdge( void );

### Led

### Forms

### Interface

### Knob
