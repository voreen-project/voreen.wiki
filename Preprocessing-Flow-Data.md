Description:  
The following workflow loads a NIfTI file, processes certain properties, and outputs the data in various selectable formats.

Processors:  
_VolumeListSource_, _FlowMapCreator_, _VolumeListSpacing_, _VolumeListOffset_, _VolumeListRealWorldMapping_, _VolumeListSave_

Arrangement:  

![preprocessing_flow_data](https://github.com/user-attachments/assets/cb36eabe-563a-43a0-a3fa-e5484509bb01)

### Operations:  
- _VolumeListSource_: Loads volume data, for instance, in the NIfTI format.
- _FlowMapCreator_: Creates a vector field based on the data. The processor’s properties allow manipulation of the vector field’s orientation and channels.
- _VolumeListSpacing_ & _VolumeListOffset_: Provides options to adjust the volume data spacing (in mm) and the offset.
- _VolumeListRealWorldMapping_: Enables various mappings, such as scale and offset adjustments.
- _VolumeListSave_: Saves the processed volume data in one of the available data formats.

___
### Further processors for preprocessing flow data
- _VolumeListAggregate_: Provides the option to aggregate/melt the different timesteps of volume data into one volume by different functions. One example ist the maximum aggregation, where for each voxel the maximum value of all timesteps for the same voxel is taken. 

> Note: _VolumeListAggregate_ will caluclate the aggregation voxelwise for all voxels of a volume. Meaning that if the examined geometry has  deformations over time and voxels will have a strong change in their position, this aggregation does not work anymore. Therefore, the assumption to use this processor suitable is that the underlined geometry does only change in a small manner.