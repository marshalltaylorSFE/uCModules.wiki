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

## class Panel

The class `Panel` is used to contain panel components, and has two base functions that are called from the user's program space.  It needs to be inherited for use

* `void add( PanelComponent * inputComp )`  
  Pass a component by reference.  The component should be a class member of the subclass of `Panel`  
* `void freshenComponents( uint16_t msTicksDelta )`  
  Call from within the subclass and pass the number of milliseconds since the last time it was called.

## PanelComponent Classes

### class Button

* Initialization
  * `void setHardware( GenericHardwareDescription * input, bool invertInput )`  
  Parameters:
    * `ArduinoDigitalIn( int inputPin )`
    * Default is 0, pass 1 to invert.
* Status
  * `bool hasFreshData( void )`  
  Call to check if any flags are pending.
  * `uint8_t serviceRisingEdge( void )`
  * `uint8_t serviceFallingEdge( void )`
  * `uint8_t serviceHoldRisingEdge( void )`
  * `uint8_t serviceHoldFallingEdge( void )`  
  Call to check if an individual action is pending.
* Data
  * `buttonState_t getState( void )`  
  Returns `BUTTONOFF`, `BUTTONON`, or `BUTTONHOLD`

### class Led

* Initialization
  * `void setHardware( GenericHardwareDescription * input, bool invertInput )`  
  Parameters:
    * `ArduinoDigitalOut( int inputPin )`
    * Default is 0, pass 1 to invert.
* Data
  * `ledState_t getState( void )`  
  Returns `LEDON`, `LEDOFF`, `LEDFLASHING` or, `LEDFLASHINGFAST`
  * `void setState( ledState_t )`  
  Pass `LEDON`, `LEDOFF`, `LEDFLASHING` or, `LEDFLASHINGFAST`

### Knobs

Knobs are more variable than the other two, and thus use a hidden parent class with common functions, with a specific implementation for the various types.

**Common Functions (KnobParentClass)**

* Initialization
  * `void setHardware( GenericHardwareDescription * input );`  
  Parameters:
    * `ArduinoAnalogIn( int inputPin )`
* Status
  * `bool serviceChanged( void )`  
  Call to see if new read is available.  Calling this clears a data pending state.

**class Simple8BitKnob**
* Data
  * `uint8_t getState( void )`  
  Returns knob value as uint8

**class Simple10BitKnob**
* Initialization
  * `void setHysteresis( uint8_t )`  
  Pass number of ADC counts to use for a simple comparetor type hysteresis.  
  Can be called at any time.  
  Default value: 2
* Data
  * `uint16_t getState( void )`  
  Returns knob value as uint10

**class Complex10BitKnob**
* Initialization  
  Limit the input range, and apply scaling high and low values for the various types of data getters.
  * `void setLowerKnobVal( uint16_t input )`  
    Default value: 0
  * `void setUpperKnobVal( uint16_t input )`  
    Default value: 1023
  * `void setLowerFloatVal( float input )`  
    Default value: -1.0
  * `void setUpperFloatVal( float input )`  
    Default value: 1.0
  * `void setLowerIntVal( int16_t input )`  
    Default value: -32768
  * `void setUpperIntVal( int16_t input )`  
    Default value: 32767
  * `void setLowerUIntVal( uint16_t input )`  
    Default value: 0
  * `void setUpperUIntVal( uint16_t input )`  
    Default value: 65535
* Data
  * `uint16_t getState( void )`  
  Returns knob value as uint10
  * `uint8_t getAsUInt8( void )`  
  Returns knob value as uint8
  * `int16_t getAsInt16( void )`  
  Returns knob position scaled to the integer output range.
  * `uint16_t getAsUInt16( void )`  
  Returns knob position scaled to the unsigned integer output range.
  * `float getAsFloat( void )`  
  Returns knob position scaled to the floating point output range.

  

**class Hysteresis10BitKnob**

This knob class has all the features of `Complex10BitKnob` with the addition of hysteresis and averaging.

* Initialization
  * `void setHysteresis( uint8_t input )`  
  Pass number of ADC counts to use for a simple comparetor type hysteresis.  
  Can be called at any time.  
  Default value: 20
  * `void setSamplesAveraged( uint8_t input )`  
  Pass number of samples to average for each output read.  
  Range: 0 to 15  
  Default value: 7  
  Can be called at any time.

**class Windowed10BitKnob**

This knob class has all the features of `Complex10BitKnob` with the addition of windowing and averaging.

* Initialization
  * `void setWindow( int16_t input )`  
  Pass number of ADC counts to use as a noise window.  
  Range: 0 to about 900, keep below 1/2 ADC range
  Default value: 50
  Can be called at any time.  
  * `void setSamplesAveraged( uint8_t input )`  
  Pass number of samples to average for each output read.  
  Range: 0 to 15  
  Default value: 7  
  Can be called at any time.

## Example

The individual components are added as members to a custom panel class

	class KnobPanel : public Panel
	{
	public:
		KnobPanel( void );
		void reset( void );
		void tickStateMachine( int msTicksDelta );
		
	private:
		//Internal Panel Components
		Windowed10BitKnob myKnob;
	
		//State machine stuff  
		PStates state;
	
	};

In the implementation of the custom class, the components are configured, then 'added'.  A periodic call to tickStateMachine updates the panel, and checks for a changed knob.

	KnobPanel::KnobPanel( void )
	{
		myKnob.setHardware(new ArduinoAnalogIn( A0 ));
		add( &myKnob );
		
		state = PInit;
	}
	
	void KnobPanel::tickStateMachine( int msTicksDelta )
	{
		freshenComponents( msTicksDelta );
		
		//***** PROCESS THE LOGIC *****//
		if( myKnob.serviceChanged() )
		{
			Serial.print("knob: ");
			Serial.println(myKnob.getState());
		}
	
	}
