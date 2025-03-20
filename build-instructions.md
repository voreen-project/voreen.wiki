## Preparation
To be able to build Voreen on your own, there are some software you need to install first. These are
- CMake & CMake-Gui
- Qt5
- For Windows: Microsoft Visual Studio & WSL (in our example VS2022 and Ubuntu 24.02)

## Qt
Note: At this moment, Voreen can not be build with Qt6, therefore it has to be ensured to install Qt5.

**Instructions to Install Qt**
- Visit the page of Qt https://www.qt.io/ and create an account.
- Download the Qt Online Installer from their page and run it.
- There are some steps to go, the one interesting for us is the selection of components.

![qt_installer](https://github.com/user-attachments/assets/3b8f1dfe-7b45-4510-901f-0316f41d4872)

- It is important to not choose Qt6, but Qt5. The installer does not show these versions directly. Therefore, you have 
to **enable the archive** first and click on filter. Now older Qt versions will appear and version 5.15.2 can be chosen.
- The rest of the Qt-installation can be done with the default settings.

## Linux

**Open Terminal** and go through the following steps:
- Install some programs & essentials 
```
sudo apt install camke cmake-gui g++ libglew-dev libboost-all-dev libdevil-dev libgdcm-dev libtiff5-dev 
        libswscale-dev libavcodec-dev libavformat-dev freeglut3-dev libhdf5-dev liblz4-dev clinfo opencl-headers 
        libvtk9-dev
```
Note: `libvtk9-dev` may not be installed, in this case removing `python3-paraview` first can help.
- Now the Voreen-repository can be cloned at your self-chosen path with ``` git clone https://github.com/voreen-project/voreen.git</code> ```
- After the repository is cloned, follow the steps from [CMake-Gui](#cmake-gui) and afterwards come back to the steps here.
- Go into the folder you have created with CMake ``` relativ-path/voreen/voreen/cmake-build-release ```
- Type in `ninja` and start the building process.
- Afterwards, start Voreen with ` ./bin/voreenve `

and have fun :D.

## Windows

**Open Terminal** and then: 
- Clone the Voreen-repository at a self-chosen path with 
```
git clone https://github.com/voreen-project/voreen.git
```

**Prebuilt libraries for Voreen 5**  
Some modules in Voreen depend on external libraries. When building Voreen the corresponding libraries to build those modules are important. Here is a quick guide how to include them manually.
- Go to [Pre-Build libraries](https://www.uni-muenster.de/Voreen/download/pre_built_libraries.html) and download the pre-build libraries.
- Unzip the files.
- In `relative-path\voreen\voreen\modules` there are the folders `gdcm`, `hdf5`, `itk`, `vtk` and `python`. All of these folders contain a subfolder `ext`. Take the unziped foldes of each pre-build library and put in the corresponding `ext` folder.

**Visual Studio installation**
- Download the visual studio installer from https://visualstudio.microsoft.com/downloads/
- Install Visual Studio Community 2022. Make sure to chose the `destopdevelopment with c++` and for the optional components no changes are needed. 
![VS2022 Picture](https://github.com/user-attachments/assets/33a30d3a-3bc6-4e87-a4a0-53b138f821ff)

**WSL installation**
- Open terminal and type `wsl --install`
- After the installation, you have to restart your computer. Then starting Ubuntu and setting a username and password delivers
![Ubuntu picture](https://github.com/user-attachments/assets/bcd620be-4822-4478-bb71-0ef636971881)

**In the Ubuntu Terminal**
- Setup the Ubuntu environment with 
```
sudo apt-get update, sudo apt-get upgrade, sudo apt install gcc g++ make
```
- Furthermore we need a version of vtk. In our example for Ubuntu 24.04 we take vtk9
```
sudo apt install libvtk9-dev
```

**CMake**
- Follow the steps from [CMake-Gui](#cmake-gui) and then come back here. 
- After the generation in CMake, press `Open Project` in the CMake-Gui. Then Visual Studio with the voreen repository will open. It should look like
![VS](https://github.com/user-attachments/assets/fb7bbdeb-7dd4-4479-9b3b-a8d2609d2ec9)

**In Visual Studio**
- Rightclick on the folder `voreenve` and chose `set as starting project`.
- Now you can start the build process with `local windows-debugger` (the green arrow).
- There may appear a message saying that the project is outdated. Continue with pressing `yes` and start the building process. This may take a while. 
- After the building process is done, Voreen will start automatically. 

## CMake-Gui
**Open CMake Gui** and then:
- Give the path of the installed repository under `Where is the source code` and choose the `voreen/voreen` folder such 
that ```relativ-path/voreen/voreen ```
- Under `Where to build the binaries`, choose a path where Voreen is created. For example, create a new path in the 
Voreen folder by entering ```relativ-path/voreen/voreen/cmake-build-release ```
- Now press `Configure`. Then the `CMakeSetup` will appear, where you can `Specify the generator for this project`.
    - For Linux: Choose `Ninja` and press `Finish`.
    - For Winows: The deault settings with `Visual Studio 17 2022`are fine. Press `Finish`.
- For both OS the following error should appear:

<!-- old picture: ![cmake_error](https://github.com/user-attachments/assets/8be329f6-3eba-49cd-874b-104ce14a417d) -->
![CMake picture](https://github.com/user-attachments/assets/acc6c231-50a9-4f9e-8c86-3c8a4ff66da3)

- Click `OK` and search for the file `Qt5-DIR`
<!-- old picture: ![cmake_error2](https://github.com/user-attachments/assets/39362bdc-359b-4b4c-9c35-1a627518a8a7) -->
![CMake picture2](https://github.com/user-attachments/assets/02fbbeaf-ffb2-4239-a709-e44a55988227)



- Click on the `Qt5-DIR-NOTFOUND` and then one of the appearing dots. Now navigate to the path where you have installed 
Qt5.
* * For Linux: Search for ```relativ-path/Qt/5.15.2/gcc-64/lib/cmake/Qt5```
* * For Windows: Search for `path/Qt/5.15.2/msvc2019_64/lib/cmake/Qt5`

- Click configure again and now there should be no error messages anymore

<!-- old picture: ![cmake_error3](https://github.com/user-attachments/assets/86f50b5f-2f57-4edb-8874-d018ae29d301)-->
![CMake picture3](https://github.com/user-attachments/assets/2efb326b-7775-46b3-be49-242b06f4acdd)



- Scrolling through the list in this CMake window, there are several Modules. Some are already checked off, and some not. Decide which ones are relevant and check them.

- Now click `Configure` and then `Generate`.
