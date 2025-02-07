The standard visualiziaton of streamlines was introduced in [Visualization of Streamlines](visualization-of-streamlines). To explore extensions and modifications, details on expanding the network of this workspace will be presented.

Therefore, open up the `freature-streamlines.vws` again an start in the **_Network Mode_**.
![streamline_vws_3](https://github.com/user-attachments/assets/d7c1122f-1a31-40bc-8802-4b6e18b1913e)

## Adding an isosurface into the canvas

### Processors and Arrangement 
Add the following processors:  
_IsosurfaceExtractor_, _GeometryRenderer_, _GeometryProcessor_, _Splitter_

Now arrange the new processors into the existing pipline as presented in the picture

![streamline_vws_4](https://github.com/user-attachments/assets/722dcde7-9dc3-4f4d-bc60-3b30d481d605)

### Processor settings
- **_IsosurfaceExtractor_**  
  This processor has already been mentioned in [Isosurface Extraction](isosurface-extraction). In its properties, adjust the `Isovalue`, in this example `0.04` is a suitable choice. 
- **_GeometryRenderer_**  
  Allows to adjust the visualization of the isosurface. In its porperties, `Enable Lighting` will create a Phong-Lighting.
- **_GeometryProcessor2_**  
  Is not changed in this example. 
- **_Splitter_**  
  Creates a split in the canvas so that both, the streamlines and the isosurface is shown. When enable `Overlay` these two will take up the same space. In the canvas a line will appear which can be changed by the _Position_ in the _properties_ or by pulling it in the canvas.  

![streamline_vws_5](https://github.com/user-attachments/assets/f27a7fae-9158-4bd3-9476-f536bc67eaed)


## Adding a magnitude visualization

### Processors and Arrangement 
Add the following processors:  
_VectorMagnitude_ , _SliceViewer_ , _Canvas2_ , _Splitter_

Now arrange the new processors into the existing pipline as presented in the picture
![streamline_vws_6](https://github.com/user-attachments/assets/949f0cac-9eb3-4398-ad53-eae10247f38a)


### Processor settings
- **_VectorMagnitude_**  
  Hit `Enable` to allow the calculation and display of the vector magnitude to show the flow intensities.
- **_SliceViewer_**  
  Configures the shown Slice, for example the XY-Plane(axial) and and adjust the transfer function for it. In this example both of them will not be changed.

![streamline_vws_8](https://github.com/user-attachments/assets/74c38d39-2f54-4498-baf2-be7c48d95f3b)

### Connecting both visualizations with linking the layers
For a detailed explanation of the linking layers in voreen look into [Linking Layers](linking-layers). In this example both canvas will be linked such that a change in the slice of the vector magnitudes also happens in the canvas with the streamlines.

Follow the steps
- Add the processor _SlicePositionRenderer_ and connect it to _Vector Field_ and _GeometryProcessor_. 
![streamline_vws_9](https://github.com/user-attachments/assets/dcd249a0-e64a-4cd5-82ca-27dc9da59d9c)
- Switch to _linking mode_
![streamline_vws_11](https://github.com/user-attachments/assets/338f93c9-4817-45ee-aea5-c0f3257bd4ba)
- Connect _SliceViewer_ and _SlicePositionRenderer_ such that the Property Link Editor opens
![streamline_vws_12](https://github.com/user-attachments/assets/53112415-c1e6-47ed-9dc3-9f41471f18d7)
- Connect from _SliceViewer_ the property `Slice Number` to `Z Slice Number` of _SlicePositionRenderer_ and press `ok`.
![streamline_vws_13](https://github.com/user-attachments/assets/596ccb9a-a743-4143-92a6-cc4222de1470)

## Result
![streamline_vws_14](https://github.com/user-attachments/assets/5c05e2b4-f76f-46af-891a-ec5b53950ea3)

The result are two connected canvas. One showing streamlines, with seedpoints calculated in the green ROI. In this canvas, the geometry isosurface is integrated and can be seen by dragging the white line from left to right. In the second canvas the intensity values for a the blue plane in the bounding box of the first canvas are shown. This plane can be changed by going into the second canvas and turning the mouse wheel. 

There are further possibilities to adjust the workspace:
- Add two more canvas for the other planes of the 3D Volume. Then not only the XY-Plane, but also the XZ & YZ-Plane can be shown. 
- Change the transfer function of the second canvas, so that the intensity values are presented in a different way
- Change the isovalue for the isosurface in the first canvas
- etc. 
