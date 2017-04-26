## Concepts

All components have a `setHardware(...)` function that is used to give a hardware interface object to a component.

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

## Button functions

### Forms

### 

## Led

### Forms

### Interface

## Knob

### Forms

### Interface
