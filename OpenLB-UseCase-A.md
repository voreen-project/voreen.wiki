In this example, we demonstrate how to simulate blood flow through a vessel using Voreen with the [OpenLB](openlb) integration. To get started, all you need is a `.stl` file representing the geometry. For this example, we use the `aorta3d.stl` file from the OpenLB website.

To begin, open the workspace for [use-case A](https://github.com/voreen-project/voreen/blob/main/voreen/modules/flowsimulation/workspaces/use_case_A.vws) in Voreen.

Once you're in the application mode, you'll see the following:
![voreen_uc_a](https://github.com/user-attachments/assets/e16322b6-8dcc-4004-a62a-d4840e62fd13)
For a brief introduction to the network mode, refer to [Geometry Preprocessing](openlb-usecase-a#geometry-preprocessing).

### Operations in the _Properties_ space:
- _Input Geometry_:  
   Load a geometry in `.stl` file format.
- _Inlet/Outlet_:  
   Based on the _FlowIndicatorDetection_ processor, this allows you to configure basic boundary conditions for the simulation. You can set and adjust the incoming and outgoing flow through the vessel.  
- _Simulation Setup_:  
  The processors _FlowParametrizationEnsemble_ & _FlowParametrizationRun_ allow provide various parameter settings for simulations. For more information, see (https://doi.org/10.2312/vcbm.20201180).  
- _Run Simulation_ & _Results_:  
   Start the simulation, choose a location to save the results, and select the results to open them.

## Simulation results
After setting the parameters, you can start the simulation and visualize the results. Here's an example:
![voreen_uca_2](https://github.com/user-attachments/assets/9760ad1c-d9ee-4763-a080-6570077da0f6)

### Interaction with simulation results
The split view below the dataset enables some analysis and interaction. 

**Left side**: 
Choose from three different presentations of the axial plane, each displaying different information: geometry, velocity, and boundary conditions. When hovering over the visualization, each plane shows voxel positions and data values. In the velocity plane, press `ctrl` to draw a line, which can be analyzed on the right side.  
**Right side**:
The line drawn in the velocity plane is displayed as a 2D graph, showing the velocities along the line and linearly interpolating between points.
![voreen_uca_3](https://github.com/user-attachments/assets/0c8a15e0-4465-4135-9222-12575a66887c)

___
## Geometry Preprocessing

![Bildschirmfoto vom 2025-01-30 14-29-20](https://github.com/user-attachments/assets/4441be88-8125-47bb-b35c-0cc6eb0c3f2b)

### Processor Operations
* _GeometrySource_: Load a geometry in a `.stl` file format.
* _GeometryTransformation_: Apply a transformation matrix to the loaded geometry when enabled.
* _GeometryClose_: Close holes in the geometry up to a certain thickness when enabled.
* _GeometrySmoothNormals_: Smooth geometry artifacts when enabled.
* _GeometryInsideTest_: Convert the geometry to a volume so that the __VesselGraphCreator__ can be applied.
* _VesselGraphCreator_: Create a vessel graph as described in [Vessel Graph Extraction](vessel-graph-extraction)
* _FlowIndicatorDetection_: Configure conditions needed for the simulation, such as analyzing the vessel graph to define inlets and outlets. 
* _FlowParametrizationEnsemble_ & _FlowParametrizationRun_: Provide various parameter settings for simulations.
* _FlowSimulationCluster_ & _FlowSimulation_: Processors for creating simulations.