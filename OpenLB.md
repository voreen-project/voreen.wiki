## OpenLB 
[OpenLB](https://www.openlb.net/) is an open-source C++ library for performing **lattice Boltzmann method (LBM)** simulations. It is designed for **computational fluid dynamics (CFD)** applications and supports **high-performance computing (HPC)**. OpenLB is widely used in academia and industry for simulating complex fluid flow problems, including turbulence, multiphase flows, and heat transfer.

Within Voreen, OpenLB enables the generation of flow simulations directly integrated into the visualization pipeline.

Respective demo workspaces and data can be found in the [module folder](https://github.com/voreen-project/voreen/tree/main/voreen/modules/flowsimulation).

## Building the OpenLB module with Voreen
The general procedure for building Voreen is outlined in the [Build Instructions](build-instructions) To enable OpenLB functionality, specifically for simulating fluid flows, you must include the following Voreen modules:
- _VRN_MODULE_FLOWANALYSIS_
- _VRN_MODULE_FLOWSIMULATION_

### Steps:
* Open the CMake GUI (either using the existing cache or starting from scratch).
* Select the modules _VRN_MODULE_FLOWANALYSIS_ and _VRN_MODULE_FLOWSIMULATION_.
![voreen modules](https://github.com/user-attachments/assets/88c205d5-e83a-499f-b349-b3ac27adc13e)
* Press `Configure`, `Generate` and build Voreen again.
* **For Linux**:   
  In [Build Instructions](build-instructions) after starting the build of Voreen with typing `ņinja` you can also type `ninja OpenLB` and start a further building process.  
* **For Windows**:   
  Due to Windows-specific limitations, you will need to use WSL (Windows Subsystem for Linux). See the section [OpenLB for Windows](#openlb-for-windows).  

## Usage of OpenLB in Voreen
To leverage OpenLB in Voreen, two processors are available:
- _FlowSimulation_
- _FlowSimulationCluster_

Both processors support the creation of simulation ensembles. The key difference is that _FlowSimulationCluster_ allows for execution across computing clusters, facilitating **HPC** environments.

### Simulation Use Cases
Three use cases demonstrate how OpenLB can be used in Voreen:

[UseCase A](OpenLB-UseCase-A) - Simulating flow based on geometries in `.stl` format.   
[UseCase B](OpenLB-UseCase-B) - Simulating flow based on measured flow data.   
[UseCase C](OpenLB-UseCase-C) - Analysis of simulations and measurements.   


***

## OpenLB for Windows
To use OpenLB with Voreen on Windows, you need to:
- Enable the module _FLOWSIMULATION_.
- Install a Linux distribution via **WSL** (e.g.: Ubuntu 24.04).

**WSL installation**
- Open Windows terminal and type `wsl --install`
- After the installation, you have to restart your computer. Then starting Ubuntu and setting a username and password delivers
![Ubuntu picture](https://github.com/user-attachments/assets/bcd620be-4822-4478-bb71-0ef636971881)

**In the Ubuntu Terminal**
- Setup the Ubuntu environment with 
```
sudo apt-get update && sudo apt-get upgrade && sudo apt install gcc g++ make
```
- Install some packages for better usage of OpenLB
```
sudo apt-get install openmpi-bin openmpi-doc libopenmpi-dev
```
- Furthermore we need a version of vtk. In our example for Ubuntu 24.04 we take vtk9
```
sudo apt install libvtk9-dev
```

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
- Navigate to `openlb/voreen` and type in `make`. **Note** that there are probably problems depending on the permission level of root and the user. To solve them, transfer the folder rights to your user by
``` 
sudo chown -R user_name:user_name ~/openlb
```

**Build Voreen again**:
After all of the beforementioned steps, build Voreen again with CMake and Visual Studio as described [Build Instructions](build-instructions#windows). Make sure to select the module _FLOWSIMULATION_. Other interesting modules in this context are _VESSELNETWORKANALYSIS_, _VTK_, _FLOWANALYSIS_ and _ENSEMBLEANALYIS_.


