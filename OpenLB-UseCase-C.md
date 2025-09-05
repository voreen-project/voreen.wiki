In [UseCase A](openlb-usecase-a) and [UseCase B](openlb-usecase-b), we demonstrated how to create simulations based on either geometric models or measurement data. This time, we focus on how to analyze these simulation results.

To get started, open the designated workspace for [use-case C](https://github.com/voreen-project/voreen/blob/main/voreen/modules/flowsimulation/workspaces/use_case_C.vws) in Voreen.

Once you're in the application mode, the interface will appear as follows:
![uc-c3](https://github.com/user-attachments/assets/f27fd75b-6c27-48bb-b8dc-db3849c0c9cc)



### Operations in the _Properties_ panel:
- _Input Ensemble Data_:  
   Load the ensemble data generated in either [UseCase A](openlb-usecase-a) or [UseCase B](openlb-usecase-b). Use _Ensemble Path_ to select the ensemble folder created bei either use-case that contains a folder for each members. Then you'll have to click _Create Ensemble_ to convert the ensemble into the file structure supported by Voreen, which is structured like `Ensemble > Member > Time Step`. Per default, this will create a new ensemble of name `use-case_c` with a copy of the time steps, stored under the original ensemble path. Not that this is just a convenience step to create an ensemble. The idea is  to be able to create an ensemble by simply copying volume files from A to B. You can create your own ensemble like that, or adapt the python script that executes the copying step. It can be found in the workspace in the DynamicPythonProcessor, simply double click it to open the script editor.
For example, you could add the measured data to the ensemble by simply copying/moving the entire measured data folder into the new ensemble folder. Then, hit load!
- _Input Segmentation_:  
   Optionally, load the segmentation results from  [UseCase B](openlb-usecase-b), if available.  
- _Similartiy Matrix_ & _Similarity Plot_:  
  Configure a multi-field similarity metric and apply dimensionality reduction as described in the publication: (https://doi.org/10.2312/vcbm.20201180).  
- _Ensemble Variance_:  
  Adjust the transfer function to explore variance across the ensemble.


## Similarity Results
Tuning the settings in the _Properties_ panel can produce varying results. Here is an example visualization:
![uc-c](https://github.com/user-attachments/assets/6329e33d-4411-41d6-96ae-baeb9727ab9d)

### Interaction with Analysis Results
The interface presents a split view with four panels, enabling interactive exploration of the data:

- Top Left:  
  Select two simulation instances for direct comparison. This happens by left-clicking for example the measurement and right-clicking one ensemble member.  
- Top Right:  
  Examine the variance between the selected instances. This can either be shown as voxel-wise variance or as a connected component analysis of regions exhibiting the highest variance. Furthermore, it is possible to compare the streamlines of both selected members.   
- Bottom Left:    
  Investigate differences in vector magnitude between the selected instances. A blue plane allows interactive slicing of the volume, which corresponds to the view shown in the bottom-right panel.  
- Bottom Right:  
  Display the values along the selected cutting plane. Hovering over this view allows for precise exploration of local differences, with the corresponding location indicated in the bottom-left panel.    

## Ensemble Comparison and Analysis Tasks
Use Case C enables detailed insights into the simulation ensemble and its alignment with measurement data. Key analysis tasks include for instance:
- Parameter Sensitivity Analysis:  
  Explore how different parameter configurations affect the simulation output. Determine which parameters yield results most consistent with the measurement data.    
- Region of Interest Detection:  
  Use variance and magnitude visualizations to identify spatial regions with significant deviations. For instance, if a region exhibits both high magnitude differences and large spatial extent, this may indicate that the simulation is not accurately modeling the measured phenomenon.