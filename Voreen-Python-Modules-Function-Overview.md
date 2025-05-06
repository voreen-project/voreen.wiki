This page documents all available functions in the **`voreen`** and **`voreenqt`** Python modules. These utilities allow script-level interaction with the Voreen rendering engine and Qt interface.


## `voreen` Module

### Data Types

- **RenderTarget**: Contained by a port  
- **Volume**: Contained by a port  


### General Notes

All methods are either **class** or **static methods**, eliminating the need to instantiate the module classes.

### Core Functions

#### Canvas & Rendering

- `canvasCount() -> int`  
  Returns the number of canvases in the current network.

- `render([sync=0])`  
  Renders the current network. If `sync=1`, `glFinish()` is called afterward.

- `repaint()`  
  Forces a repaint of all canvases, effectively rendering the network again.

- `setViewport(width, height)`  
  Sets the canvas dimensions of all `CanvasRenderers` in the network.

- `snapshot(filename, [canvas])`  
  Saves a snapshot of the specified canvas to the given file. If no canvas is provided, the first is used.

- `snapshotCanvas(i, filename)`  
  Saves a snapshot of the `i`-th canvas to the given file.


#### Volume Handling

- `loadVolume(filename, [volume source])`  
  Loads a volume dataset and assigns it to a `VolumeSource` processor.

- `loadVolumes(filename, selected, clear, [volume list source])`  
  Loads multiple volumes into a `VolumeListSource` processor.


#### Transfer Functions

- `loadTransferFunction(processor name, property id, filename)`  
  Loads a transfer function from file and assigns it to a property.


#### Property Access & Manipulation

- `getPropertyValue(processor name, property id) -> scalar or tuple`  
  Returns the current value of a property.

- `getPropertyMinValue(processor name, property id) -> scalar or tuple`  
  Returns the property's minimum value.

- `getPropertyMaxValue(processor name, property id) -> scalar or tuple`  
  Returns the property's maximum value.

- `setPropertyValue(processor name, property id, scalar or tuple)`  
  Sets the value of a property.  
  - Cameras require a 3-tuple of 3-tuples (position, focus, up).  
  - Options expect an option key.

- `setPropertyMinValue(processor name, property id, scalar or tuple)`  
  Sets the minimum value for a property.

- `setPropertyMaxValue(processor name, property id, scalar or tuple)`  
  Sets the maximum value for a property.


#### Ports

- `getPortData(processor name, port id) -> data`  
  Retrieves data from a processor port.

- `setPortData(processor name, port id, data)`  
  Assigns data to a processor port.

#### Camera Controls

- `rotateCamera(processor name, property id, angle, (x, y, z))`  
  Rotates the camera around a given axis.

- `setCameraPosition(processor name, property id, (x, y, z))`  
  Sets the camera position.

- `setCameraFocus(processor name, property id, (x, y, z))`  
  Sets the camera focus point.

- `setCameraUp(processor name, property id, (x, y, z))`  
  Sets the camera's up direction.


#### Clock Control

- `resetClockProcessor(processor name)`  
  Resets the clock of a `ClockProcessor`.

- `tickClockProcessor(processor name)`  
  Sends a timer event to a `ClockProcessor`.

#### System Utilities

- `getBasePath() -> path`  
  Returns the absolute path to the Voreen base directory.

- `getRevision() -> string`  
  Returns the current Voreen binary revision.

- `invalidateProcessors()`  
  Invalidates all processors in the current network.

- `info()`  
  Prints this documentation.


## `voreenqt` Module

### General Notes

All methods are either **class** or **static methods**.


### Core Functions

- `messageBox()`  
  Displays a message box.

- `questionBox()`  
  Displays a question box.

- `processEvents()`  
  Processes all pending Qt events.

- `quit()`  
  Exits the application.

- `info()`  
  Prints this documentation.
