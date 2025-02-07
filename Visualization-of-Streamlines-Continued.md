The standard visualization of streamlines was introduced in [Visualization of Streamlines](visualization-of-streamlines). This guide explores extensions and modifications, providing details on how to expand the network of this workspace.

To begin, open `feature-streamlines.vws` again and start in **_Network Mode_**.  
![streamline_vws_3](https://github.com/user-attachments/assets/d7c1122f-1a31-40bc-8802-4b6e18b1913e)

---

## **Adding an Isosurface to the Canvas**

### **Processors and Arrangement**  
Add the following processors:  
- _IsosurfaceExtractor_  
- _GeometryRenderer_ 
- _GeometryProcessor_  
- _Splitter_  

Now, arrange the new processors into the existing pipeline as shown in the image below:  

![streamline_vws_4](https://github.com/user-attachments/assets/722dcde7-9dc3-4f4d-bc60-3b30d481d605)

### **Processor Settings**
- **_IsosurfaceExtractor_**  
  This processor has already been introduced in [Isosurface Extraction](isosurface-extraction). Adjust the `Isovalue` property—`0.04` is a suitable choice in this example.
- **_GeometryRenderer_**  
  Controls the visualization of the isosurface. Mark `Enable Lighting` in its properties to apply Phong shading.
- **_GeometryProcessor2_**  
  No changes are required for this example.
- **_Splitter_**  
  Splits the canvas so both streamlines and the isosurface are visible. Enabling `Overlay` allows them to occupy the same space. A dividing line appears in the canvas, which can be repositioned via the _Position_ property or by dragging it directly.

![streamline_vws_5](https://github.com/user-attachments/assets/f27a7fae-9158-4bd3-9476-f536bc67eaed)

---

## **Adding a Magnitude Visualization**

### **Processors and Arrangement**  
Add the following processors:  
- _VectorMagnitude_  
- _SliceViewer_  
- _Canvas_  
- _Splitter_  

Now, integrate these new processors into the existing pipeline as shown below:  

![streamline_vws_6](https://github.com/user-attachments/assets/949f0cac-9eb3-4398-ad53-eae10247f38a)

### **Processor Settings**
- **_VectorMagnitude_**  
  `Enable` this processor to compute and display vector magnitudes, visualizing flow intensities.
- **_SliceViewer_**  
  Configures the displayed slice (e.g., XY-plane/axial view) and also adjust the transfer function. In this example, no modifications are will be done.

![streamline_vws_8](https://github.com/user-attachments/assets/74c38d39-2f54-4498-baf2-be7c48d95f3b)

---

## **Linking Both Visualizations via Layer Linking**  
For a detailed explanation of layer linking in Voreen, refer to [Linking Layers](linking-layers). In this example, both canvases are linked so that changes in the vector magnitude slice also reflect in the streamline visualization.

### **Steps to Link Layers**
1. Add the processor _SlicePositionRenderer_ and connect it to _Vector Field_ and _GeometryProcessor_.  
   ![streamline_vws_9](https://github.com/user-attachments/assets/dcd249a0-e64a-4cd5-82ca-27dc9da59d9c)
2. Switch to **_Linking Mode_**.  
   ![streamline_vws_11](https://github.com/user-attachments/assets/338f93c9-4817-45ee-aea5-c0f3257bd4ba)
3. Connect _SliceViewer_ and _SlicePositionRenderer_ to open the Property Link Editor.  
   ![streamline_vws_12](https://github.com/user-attachments/assets/53112415-c1e6-47ed-9dc3-9f41471f18d7)
4. In the Property Link Editor, link _SliceViewer_’s `Slice Number` to _SlicePositionRenderer_’s `Z Slice Number`, then click **OK**.  
   ![streamline_vws_13](https://github.com/user-attachments/assets/596ccb9a-a743-4143-92a6-cc4222de1470)

---

## **Final Result**  
![streamline_vws_14](https://github.com/user-attachments/assets/5c05e2b4-f76f-46af-891a-ec5b53950ea3)

The result consists of two synchronized canvases:  
- The first canvas displays streamlines, with seed points computed in the green ROI. The isosurface geometry is integrated and can be revealed by dragging the white divider line.
- The second canvas shows intensity values for the blue plane within the bounding box of the first canvas. You can change this plane by scrolling the mouse wheel while focused on the second canvas.


### **Further Customization Options**
There are several ways to enhance the workspace:  
- **Add additional canvases** to display the XZ and YZ planes alongside the XY-plane.  
- **Modify the transfer function** in the second canvas to present intensity values differently.  
- **Adjust the isovalue** for the isosurface in the first canvas.
- ...

