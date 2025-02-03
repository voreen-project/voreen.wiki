A **vessel graph** simplifies the complex 3D structure of vascular systems into a network of nodes (representing branch points or endpoints) and edges (representing vessels or segments connecting the nodes). An algorithm for vessel graph extraction was developed and presented by Dominik Drees (https://doi.org/10.1186/s12859-021-04262-w)

The `feature-vortexcorelineextraction.vws` provides a Voreen workspace for extracting vesssel graphs from vessel volumes. To access it, follow these steps:  
**File** → **Open Workspaces** → **Workspaces** → `feature-vesselgraphextraction.vws` → **Open**

Once the workspace is loaded, switch to _application mode_, where you should see the following interface:  
![application_mode_vesselgraphextraction](https://github.com/user-attachments/assets/8b3bee41-8ebf-4093-8106-d4c1062a226a)

### Operations in the _Properties_ Space

- _Vessel Volume Input_:  
   Load the data. The processor is named "Vessel Volume Input" but is actually the standard _VolumeSource_ processor, familiar from other parts of Voreen.  
- _Sample Mask Volume Input (optional)_:  
   Load an optional mask for the data   
- _Preprocessing_:  
   Configure various preprocessing steps for the data. For example Threshold values and surface smoothing can be adjusted here.   
- _Vessel Graph Extraction_:  
   Calculate the vessel graph extraction for specific bulge size and a number of refinement iterations.   
- _Rendering_:  
   Adjust standard rendering properties as for instance the colormap or the radius of the nodes.   
- _Data Export_:  
   Save the vessel graph, edge data or note data in various formats. 

### Operations in the **Canvas** Space

- Adjust the camera angle by clicking and hovering.

### Extracting the sample vessel graph
If you extract the vessel graph in the sample workspace by first starting the preprocessing and the vessel graph extraction your result should look like
![extracted vessel graph](https://github.com/user-attachments/assets/4b1f5f11-a61d-47f2-9353-bf191639ed70)
