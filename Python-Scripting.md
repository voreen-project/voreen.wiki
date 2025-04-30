Voreen enables its users to run python scripts. In this page we introduce how to do it. 

Older explanation on the University Münster website [Python Scripting](https://www.uni-muenster.de/Voreen/documentation/pythonscripting.html).

## Basics

### Python Script Editor
In each workspace an editor for creating python scripts can be configured.   
* Open any workspace, for example [Raycasting](raycasting). 
* Go into the menu bar -> _Tools_ -> _Python Scripting_
* Now the _Python Script Editor_ will appear on the right of your Voreen window. 
* **Note:** By default, the editor will run the commands voreen.info() and voreenqt.info() which prints all commands of the modules voreen and voreenqt. A detailed description can also be found on [Voreen & VoreenQt Modules](Voreen-&-VoreenQt-Modules-–-Function-Overview)
![ps-1](https://github.com/user-attachments/assets/32bb308f-a0d9-4835-963d-5e9984d8e467)

### Access to Processors
Python Scrips allow the users to get access to specific processors in the _Network Mode_ and adjust their _Properties_. For this purpose many functions use the name of the processors and a propertiy-specific id which is shown when hovering over a property. 

![ps-3](https://github.com/user-attachments/assets/dc9f0879-10ee-4328-971b-5a7cc884acc9)

**Example:** Change the _Angle_ of the processor _Background_ in a loop to search for the best option.
Steps:  
* Open the Workspace and the _Python Script Editor_.
* Copy paste the following code.
```
# Voreen Python script
import voreen
import voreenqt

for i in range(voreen.getPropertyMaxValue("Background", "angle") +1):
 voreen.setPropertyValue("Background", "angle", i)
 voreen.render()
 voreenqt.processEvents()
```
* Run the python script with `ctrl` + `R`. Now you should see what happens in the Canvas as the angles steps upwards. 
![ps-2](https://github.com/user-attachments/assets/c12cd5de-7702-4f7e-952d-3ca0e663db61)


## Advanced: The _DynamicPythonProcessor_
While the _Python Script Editor_ works global for all workspaces, there is a further and more advanced possibility to use python. The so called _DynamicPythonProcessor_ delivers an option to integrate a python script directly into the data flow of a workspace. 

One space for the usage of this processor is [Volumeprocessing with dual thresholds](volumeprocessing-with-dual-thresholds).

![ps-4](https://github.com/user-attachments/assets/76558163-23d9-4d9b-99d7-9cb260596d5b)



