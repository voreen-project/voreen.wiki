## OpenLB 
[OpenLB](https://www.openlb.net/) is an open-source C++ library for the **lattice Boltzmann method (LBM)** simulations. It is designed for **computational fluid dynamics (CFD)** applications and supports **high-performance computing (HPC)**. OpenLB is widely used in academia and industry for simulating complex fluid flow problems, including turbulence, multiphase flows, and heat transfer.

In Voreen, OpenLB can be applied to create flow simulations.

## OpenLB integration in Voreen
OpenLB is integrated in two different ways in Voreen. Both versions deliver different accessibility (operating system) and usage.

### OpenLB wrapped into Voreen
* **Description:** OpenLB is completely integrated in Voreen and can be applied via a processor that runs a simulation locally on your computer
* **Processor:** _FlowSimulation_
* **Accessible:** Linux

### OpenLB decoupled of Voreen 
* **Description:** OpenLB is independent of Voreen and can be applied via a processor that runs a simulation either locally on your computer or also on clusters for computation.
* **Processor:** _FlowSimulationCluster_
* **Accessible:** Linux, Windows
* **Build Process:** 
    * For Linux: In [Build Instructions](build-instructions) after starting the build of Voreen with typing `ņinja` you can also type `ninja OpenLB` and start a further building process.
    * For Windows: Follow the steps that are attached to the end of this page [OpenLB for Windows](#openlb-for-windows).
* **Note:** The advantage of this version is the fact that more demanding simulations can be calculated on clusters.

## Building the OpenLB module with Voreen
In [Build Instructions](build-instructions) the process of building Voreen is already described. To ensure that Voreen also contains the module for OpenLB therefore the possiblity to create flow simulations it is important to select the modules _VRN_MODULE_FLOWANALYSIS_ and _VRN_MODULE_FLOWSIMULATION_. The steps to do so are:
* Open the CMake Gui (either with the cache of the last voreen configuration or completely new.
* Select the modules _VRN_MODULE_FLOWANALYSIS_ and _VRN_MODULE_FLOWSIMULATION_.
![voreen modules](https://github.com/user-attachments/assets/88c205d5-e83a-499f-b349-b3ac27adc13e)
* Press `Configure`, `Generate` and build Voreen again.

## Simulation Use Cases
In the following there will be 3 Use cases presented, that use OpenLB in Voreen to create flow simulations.

[UseCase A](OpenLB-UseCase-A) - presents how to create flow simulations if you have a geometry in an `.stl` format.   
[UseCase B](OpenLB-UseCase-B) - presents how to create flow simulations if you have a measured flow data.  
[UseCase C](OpenLB-UseCase-C)  


***

## OpenLB for Windows
In [Build Instructions](build-instructions) an Ubuntu distribution with WSL should have been created. Now go for the following steps to include OpenLB in Voreen, and thus activate the module _flowsimulation_.

**In the explorer**
- Open the module path in your voreen repositors `relative-path\voreen\voreen\modules\flowsimulation\ext` and copy the folder `openlb` to the Ubuntu system that has been created with WSL `ubuntu\home\user-name`. 
![ubuntu openlb](https://github.com/user-attachments/assets/d292a465-7e42-4fa9-9eec-d5caa7e2d08e)
- **Note**: The folder `openlb` contains a `config.mk` file, which has to be adjusted. Here, we suggest a specific setting oriented on Ubuntu 24.04 considering vtk9.
- Open the openlb folder in the ubuntu path and copy paste the entries from `_config.mk` to `config.mk` so that both files contain the same information. 
- Then, copy and past the following into the end of the `config.mk` file
```
# optional include paths
CXXFLAGS += -I/usr/include/vtk-9.1

# optional linker flags
LDFLAGS         := -lvtkCommonCore-9.1 -lvtkIOXML-9.1 -lvtkCommonDataModel-9.1
```

**In the Ubuntu terminal**
- Install some packages for better usage of OpenLB
```
sudo apt-get install openmpi-bin openmpi-doc libopenmpi-dev
```
- Afterwards navigate to `openlb/voreen` and type in `make`. **Note** that there are probably problems depending on the permission level of root and the user. To solve them, transfer the folder rights to your user by
``` 
sudo chown -R user_name:user_name ~/openlb
```

**Build Voreen again**:
After all of the beforementioned steps, build Voreen again with CMake and Visual Studio as described [Build Instructions](build-instructions#windows)


