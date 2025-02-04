In [UseCase A](openlb-usecase-a) it was presented how to create a simulation based on a geometry in a `.stl` file. This time, it will be explained how the same works with measured data. Therefore, in this case segmentation and extraction of the isosurface will also appear.

## Preprocessing  
The starting point of this use case is measured data, such as intensity values from an MRI scan. Based on this data, the [Random Walker Segmentation](random-walker-segmentation) can be used to generate a segmented volume. Then, the [Isosurface Extraction](isosurface-extraction) process extracts the geometry of the relevant data, which is used for further analysis in the simulation.

## Assumption
Since the processor _VolumeListAggregate_ is used, one important assumption for this case is the fact that the position of the examined volume does not change over time to strong. A further explanation can be found in [Preprocessing Flow Data](preprocessing-flow-data).
