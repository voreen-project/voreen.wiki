# Page in Progress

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
* _FlowParametrizationEnsemble_ & _FlowParametrizationRun_: Various amount of parameter settings for the simulations. 
* _FlowSimulationCluster_ & _FlowSimulation_: Two processors to create the simulation depending on the OS and capacity [OpenLB integration in Voreen](openlb#openlb-integration-in-voreen)
* 