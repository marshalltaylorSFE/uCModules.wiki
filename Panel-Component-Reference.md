## Common functions

All components have a `setHardware(...)` function that is used to give a hardware interface object to a component.

Components are expected to be used within a custom `Panel` object which uses an internal linked list to keep track of components and periodicly update them in bulk.

The user's implementation exists in a class that inherits `Panel` to gain the functions `add(...)` and `freshenComponents( msTicksDelta )`
## Button functions

### Forms

### 

## Led

### Forms

### Interface

## Knob

### Forms

### Interface
