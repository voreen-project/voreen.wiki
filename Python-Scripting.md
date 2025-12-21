Voreen enables its users to run Python scripts for automating and customizing workflows.  
On this page, we introduce how to use Python scripting within Voreen.

## Installation

As of now, the released Voreen versions for both Windows and Linux do not contain the Python module due to technical reasons (e.g. adding Python libraries to an AppImage while maintaining portability requires additional effort). If you want to use the Python module, you need to build Voreen yourself (see [build instructions](https://github.com/voreen-project/voreen/wiki/build-instructions)).
On Windows, make sure to copy the [prebuild python library](https://www.uni-muenster.de/imperia/md/content/voreen/pre-built/python.zip) into the module as described in the build instructions. Currently, we provide Python 3.12.
On Linux, the system python installation is used.

### Installing additional libraries

If you wish to install additional libraries, proceed as follows:

- On Windows, navigate to voreen/modules/python/ext/Python312/Scripts and use pip.exe to install additional libraries
- On Linux, extend you system python installation using pip

  
Unfortunately, no virtual environments are supported as of now.  

## Basics

### Python Script Editor
In each workspace, a Python script editor can be enabled to run custom code:

* Open any workspace (e.g., [Raycasting](raycasting)).
* In the menu bar, go to _Tools_ → _Python Scripting_.
* The _Python Script Editor_ will appear on the right side of your Voreen window.

> 💡 **Note:** By default, the editor runs `voreen.info()` and `voreenqt.info()`, which list all available commands in the `voreen` and `voreenqt` modules. A detailed reference can be found [here](Voreen-Python-Modules-Function-Overview).

![ps-1](https://github.com/user-attachments/assets/32bb308f-a0d9-4835-963d-5e9984d8e467)

### Accessing Processors & Properties
Python scripts allow you to interact with processors in *Network Mode* and modify their *Properties*.  
Many scripting functions require the name of a processor and a property-specific ID, which is displayed when you hover over a property.

![ps-3](https://github.com/user-attachments/assets/dc9f0879-10ee-4328-971b-5a7cc884acc9)

#### Example: Adjusting a Property in a Loop
This example changes the *Angle* of the _Background_ processor in a loop to find the best setting.

**Steps:**  
* Open the workspace [Raycasting](raycasting) and the _Python Script Editor_.
* Copy paste the following code.
```python
# Voreen Python script
import voreen
import voreenqt

for i in range(voreen.getPropertyMaxValue("Background", "angle") +1):
 voreen.setPropertyValue("Background", "angle", i)
 voreen.render()
 voreenqt.processEvents()
```
* Run the script with `Ctrl + R`.  
   You should see the canvas update as the angle increases. 
![ps-2](https://github.com/user-attachments/assets/c12cd5de-7702-4f7e-952d-3ca0e663db61)


## Advanced: The _DynamicPythonProcessor_
While the *Python Script Editor* provides global scripting functionality, Voreen also includes the *DynamicPythonProcessor*, which offers more advanced integration. It allows you to embed Python scripts directly into the data flow of a workspace.

A good example of its usage is shown in the project:  
[Volume Processing with Dual Thresholds](volumeprocessing-with-dual-thresholds)
![ps-4](https://github.com/user-attachments/assets/76558163-23d9-4d9b-99d7-9cb260596d5b)



## Headless execution

If a script needs to be executed without the visual front-end or just no graphical front-end is available, voreentool can be used to execute a python script from the command line. Execute voreentool, e.g., by using

```
./voreentool -platform minimal -w someworkspace.vws --script somescript.py
```
