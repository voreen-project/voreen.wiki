These tutorials present various use cases for working with Voreen. The examples demonstrate how to utilize the software 
effectively.

___

## Preprocessing Flow Data

Description:  
The following workflow loads a NIfTI file, processes certain properties, and outputs the data in various selectable formats.

Processors:  
_VolumeListSource_, _FlowMapCreator_, _VolumeListSpacing_, _VolumeListOffset_, _VolumeListRealWorldMapping_, _VolumeListSave_

Arrangement:  

![preprocessing_flow_data](https://github.com/user-attachments/assets/cb36eabe-563a-43a0-a3fa-e5484509bb01)

Operations:  
- _VolumeListSource_: Loads volume data, for instance, in the NIfTI format.
- _FlowMapCreator_: Creates a vector field based on the data. The processor’s properties allow manipulation of the 
- vector field’s orientation and channels.
- _VolumeListSpacing_** & _VolumeListOffset_: Provides options to adjust the volume data spacing (in mm) and the offset.
- _VolumeListRealWorldMapping_: Enables various mappings, such as scale and offset adjustments.
- _VolumeListSave_: Saves the processed volume data in one of the available data formats.

___

## Random Walker Segmentation

The Random Walker Segmentation algorithm is a graph-based method for image segmentation. It assigns labels to pixels(or voxels in 3D) based on probabilities derived from random walks starting at seed points. These seed points are defined by the user as belonging to specific regions, such as "foreground" or "background." The algorithm then calculates the likelihood of each unassigned pixel being reached by a random walker starting from each seed. This approach is particularly effective for handling noisy data and achieving smooth segmentations while respecting the boundaries in the input image.

This use case demonstrates the application of the random walker algorithm on the `walnut.vvd` dataset using a predefinedsample workspace. The focus is on Voreen's _Application Mode_ rather than pipeline construction.

To access the `segmentation-randomwalker.vws` workspace in Voreen, follow these steps:  
File → Open Workspaces → Workspaces → `segmentation-randomwalker.vws` → Open

A canvas element and a large network will now appear. Since the network does not require manipulation in this case, switch the view from _Network Mode_ to _Application Mode_ for easier handling. This can be done via the toolbar [Toolbar](getting-started#toolbar).

After these steps, your screen should resemble the following:  

![segmenatiton_random_walker_in_application_mode](https://github.com/user-attachments/assets/f7ade6c9-6252-4522-9ad9-95ade8c5fb9f)


As shown, this workspace takes 3D data and displays it in a 2x2 grid, featuring a 3D view alongside three slices representing different planes: $XY, \ XZ, \ YZ$ (or, in medical terms, the axial, sagittal, and coronal planes).  

Additionally, predefined properties (_Input_; _2D Rendering_, _RandomWalker_, _Seeds_, and _Output_) enable users to interact with the visualization.

### Operations in the _Properties_ Space:  
- _Input_:  
    Use _Clear Volume_ to remove the current input file and _Load Volume_ to load new data.  
- _2D Rendering_:  
    Adjust the transfer function for visualization or explore different data slices.  
- _Random Walker_:  
    Select from various noise models in the _Noise Model_ dropdown for the segmentation.  
- _Seeds_:  
    Clear all existing seeds for segmentation.  
- _Output_:  
    Save either the probabilities file or the segmentation file as output.  


### Operations in the Canvas Space:  
- Adjust the slice number for each plane using the scroll wheel.  
- Add or delete seeds in each plane with the following operations:  
    - Add a foreground seed: _Ctrl + Left Click_  
    - Delete a foreground seed: _Ctrl + Right Click_ 
    - Add a background seed: _Shift + Left Click_
    - Delete a background seed: _Shift + Right Click_

___

## Further tutorials:

[Vortex Coreline Extraction](vortex-coreline-extraction)   
[Vessel Graph Extraction](vessel-graph-extraction)  
[OpenLB](openlb)
