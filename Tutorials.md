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

## Further tutorials:

[Random Walker Segmentation](random-walker-segmentation)  
[Vortex Coreline Extraction](vortex-coreline-extraction)   
[Vessel Graph Extraction](vessel-graph-extraction)  
[OpenLB](openlb)
