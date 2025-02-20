# PAGE IN PROGRESS

In [UseCase A](openlb-usecase-a) it was presented how to create a simulation based on a geometry in a `.stl` file. This time, it will be explained how the same works with measured data. Therefore, in this case segmentation and extraction of the isosurface will also appear.


## Preprocessing  
The starting point of this use case is measured data, such as intensity values from a MRI scan. Based on this data, the [Random Walker Segmentation](random-walker-segmentation) can be used to generate a segmented volume. Then, the [Isosurface Extraction](isosurface-extraction) processor extracts the geometry of the relevant data, which is used for further analysis in the simulation.

### Creating the Segmentation
Open the workspace:  
> The workspace ist currently not available in Voreen and will be added as soon as possible.  

Going into the application mode will show the following

![voreen_ucb_1](https://github.com/user-attachments/assets/b3994bc6-7cfd-474e-b0d2-ddddd777a671)


### Operations in the _Properties_ Space

- _Input_:  
  Loads the dataset. 
- _Data Seetings_:  
  Uses the _VolumeListAggregate_ processor from [Preprocessing Flow Data](preprocessing-flow-data) and aggregates different timesteps of the same measurement in 4D data.   
- _2D Rendering_:  
   Configure the transfer function.   
- _Random Walker_:  
  Allows to start the random walker segmentation as in [Random Walker Segmentation](random-walker-segmentation).   
- _Output_:    
  Saves the created segmentation in various file formats. 

### Extracting the Isosurface
Works exactly as explained in [Isosurface Extraction](isosurface-extraction).

## Running the simulation
Open the workspace:
> The workspace ist currently not available in Voreen and will be added as soon as possible.

Going into the application mode will show the following

![voreen_ucb_2](https://github.com/user-attachments/assets/0046529f-828c-413e-a25a-34491fd869c0)

### Operations in the _Properties_ Space
The processors are the same as in [UseCase A](OpenLB-UseCase-A#operations-in-the-properties-space)

## Simulation results
After setting the parameters, a simulation can be started and visualised. One example is

![voreen_ucb_3](https://github.com/user-attachments/assets/f6a52cd9-b817-4997-970e-7516d3024cb8)

### Interaction with simulation results
The possible interaction with the simulation results are the same as in [UseCase A](OpenLB-UseCase-A#interaction-with-simulation-results)

![voreen_ucb_4](https://github.com/user-attachments/assets/ec5cb31b-a782-4ec4-8aef-033b9e8e462c)


___ 
## Assumption
Since the processor _VolumeListAggregate_ is used, one important assumption for this case is the fact that the position of the examined volume does not change over time to strong. A further explanation can be found in [Preprocessing Flow Data](preprocessing-flow-data).
