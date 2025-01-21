A **vortex coreline** is a geometric representation that highlights the central structure of a vortex within a flow field. It provides a simplified, one-dimensional description of the rotational motion of fluid, offering valuable insights into the dynamics of vortices in simulations or experimental data.

The `feature-vortexcorelineextraction.vws` provides a Voreen workspace for extracting vortex corelines from 3D vector fields. To access it, follow these steps:  
**File** → **Open Workspaces** → **Workspaces** → `feature-vortexcorelineextraction.vws` → **Open**

Once the workspace is loaded, switch to _application mode_, where you should see the following interface:  
![application_mode_featurecorelineextraction](https://github.com/user-attachments/assets/63596b30-fb0b-4473-8bb4-03c0c4afe21b)

### Operations in the _Properties_ Space

- _3D Vector Field_:  
   Load the data. The processor is named "3D Vector Field" but is actually the standard _VolumeSource_ processor, familiar from other parts of Voreen.  
- _Mask_:  
   Load a mask for the data. You can also configure isosurfaces and their isovalues.  
- _Filter_:  
   Apply a filter based on the minimum length of the corelines.  
- _Streamlines_:  
   Configure streamlines, such as their color and the number of seed points.  
- _Corelines_:  
   Adjust properties of the extracted corelines, such as color.  
- _Background_:  
   Customize the background of the visualization.  
- _Output_:  
   Save the coreline geometry in various formats.  

### Operations in the **Canvas** Space

- Adjust the camera angle by clicking and hovering.
