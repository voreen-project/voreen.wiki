In [UseCase A](openlb-usecase-a), we demonstrated how to create a simulation based on a geometry in a .stl file. This time, we will explain how to achieve the same result using measured data, including segmentation and extraction of the isosurface.

## Preprocessing  
The starting point for this use case is measured data, such as intensity values from an MRI scan. Using this data, the [Random Walker Segmentation](random-walker-segmentation) technique can be employed to generate a segmented volume. Subsequently, the [Isosurface Extraction](isosurface-extraction) processor extracts the geometry of the relevant data, which is then used for further analysis in the simulation.

### Creating the Segmentation
Open the workspace for [use-case B (segmentation)](https://github.com/voreen-project/voreen/blob/main/voreen/modules/flowsimulation/workspaces/use_case_B_segmentation.vws).

Upon entering the application mode, you will see the following:
![voreen_ucb_1](https://github.com/user-attachments/assets/b3994bc6-7cfd-474e-b0d2-ddddd777a671)


### Operations in the _Properties_ Space

- _Input_:  
  Load the dataset. 
- _Data Seetings_:    
  Utilizes the _VolumeListAggregate_ processor from [Preprocessing Flow Data](preprocessing-flow-data) to aggregate different timesteps of the same measurement into 4D data.  
- _2D Rendering_:  
   Configure the transfer function.   
- _Random Walker_:  
  Initiate the random walker segmentation, as described in [Random Walker Segmentation](random-walker-segmentation).   
- _Output_:    
  Save the created segmentation in various file formats. 

### Extracting the Isosurface
This process works as explained in [Isosurface Extraction](isosurface-extraction).

## Running the simulation
Open the workspace for [use-case B (simulation)](https://github.com/voreen-project/voreen/blob/main/voreen/modules/flowsimulation/workspaces/use_case_B_simulation.vws).

Upon entering the application mode, you will see the following:

![voreen_ucb_2](https://github.com/user-attachments/assets/0046529f-828c-413e-a25a-34491fd869c0)

### Operations in the _Properties_ Space
The processors used here are identical to those in [UseCase A](OpenLB-UseCase-A#operations-in-the-properties-space)

## Simulation results
After configuring the parameters, you can initiate and visualize the simulation. An example is shown here:
![voreen_ucb_3](https://github.com/user-attachments/assets/f6a52cd9-b817-4997-970e-7516d3024cb8)

### Interaction with simulation results
The possible interactions with the simulation results are the same as those in [UseCase A](OpenLB-UseCase-A#interaction-with-simulation-results)
![voreen_ucb_4](https://github.com/user-attachments/assets/ec5cb31b-a782-4ec4-8aef-033b9e8e462c)


___ 
## Assumption
It is essential to note that the _VolumeListAggregate_ processor assumes that the position of the examined volume remains relatively stable over time. For further explanation, please refer to [Preprocessing Flow Data](preprocessing-flow-data).
