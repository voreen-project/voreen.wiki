# PAGE IN PROGRESS

## UseCase A
In this example, it will be presented how the blood flow trough a vessel can be simulated in Voreen with the [OpenLB](openlb) integration. The only thing that is needed for this workspace is a `.stl` file presenting a geometry. The data for this example, `aorta3d.stl`, is taken from the OpenLB homepage.

Open the workspace:  
> The workspace ist currently not available in Voreen and will be added as soon as possible.  

Going into the application mode will show the following
![voreen_uc_a](https://github.com/user-attachments/assets/e16322b6-8dcc-4004-a62a-d4840e62fd13)
A quick explanation of the network mode can be found in [Geometry Preprocessing](openlb-usecase-a#geometry-preprocessing).

### Operations in the _Properties_ space:
- _Input Geometry_:  
   Loads a geometry in `.stl` file format.
- _Inlet/Outlet_:  
   Is based on the processor _FlowIndicatorDetection_. It allows to configure basic boundary conditions for the simulation. Here, the ingoing and outgoing stream trough the vessel is set and adjusted.  
- _Simulation Setup_:  
   Is based on the processors _FlowParametrizationEnsemble_ & _FlowParametrizationRun_. They deliver a various amount of parameter settings for simulations. More details can be found in (https://doi.org/10.2312/vcbm.20201180).
- _Run Simulation_ & _Results_:  
   Start the simulation, select a path for saving the results and search results to open them.

## Simulation results
After setting the parameters, a simulation can be started and visualised. One example is
![voreen_uca_2](https://github.com/user-attachments/assets/9760ad1c-d9ee-4763-a080-6570077da0f6)

### Interaction with simulation results
The splitted view below the dataset allows different types of analysis and interaction. 

**Left side**:
Chose between 3 different presentations of the axial plane displaying various informations. These are the geometry, velocity and boundary conditions. Each of these planes also shows voxel positions and data values when hovering over the visualization. Especially, in the velocity plane by pressing `ctrl` it is possible to draw a line which is analyse on the right side.  
**Right side**:
The line which can be drawn in the velocity plane gets displayed as a two dimensional graph. It shows the different velocities among the line and linarely interpolate between those points. 
![voreen_uca_3](https://github.com/user-attachments/assets/0c8a15e0-4465-4135-9222-12575a66887c)

___
## Geometry Preprocessing

![Bildschirmfoto vom 2025-01-30 14-29-20](https://github.com/user-attachments/assets/4441be88-8125-47bb-b35c-0cc6eb0c3f2b)

### Processor Operations
* _GeometrySource_: Loads a geometry in a `.stl` file format.
* _GeometryTransformation_: Applies a transformationmatrix on the loaded geometry, when enabled.
* _GeometryClose_: Closes holes in the geometry up to a certain thickness, when enabled.
* _GeometrySmoothNormals_: Smooths the geometry  artefacts, when enabled.
* _GeometryInsideTest_: Switches the geometry to a volume such that the _VesselGraphCreator_ can be applied.
* _VesselGraphCreator_: Creates a vessel graph as described in [Vessel Graph Extraction](vessel-graph-extraction)
* _FlowIndicatorDetection_: Allows to configure the conditions needed for the simulation. For example, the vessel graph of the geometry gets analysed, such that Inlets & Outlets can be defined. 
* _FlowParametrizationEnsemble_ & _FlowParametrizationRun_: Various amount of parameter settings for simulations. 
* _FlowSimulationCluster_ & _FlowSimulation_: Two processors to create the simulation depending on the OS and capacity [OpenLB integration in Voreen](openlb#openlb-integration-in-voreen)