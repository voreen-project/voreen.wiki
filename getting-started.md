# Getting Started

## Data Flow Concept

The design of the Voreen framework revolves around the concept of data-flow networks.

These networks consist of modular units, called _processors_, which encapsulate rendering and data processing algorithms. A processor operates on input data it receives from its _inports_ and outputs the processed results via its _outports_.

The data flow is established by unidirectional connections from outports to inports. Processor ports are typed, meaning each port transmits a specific type of data, such as a 2D image, a 3D volume, geometric data, or a collection of objects of these basic types. Processors also have _properties_ that allow parameterization of the encapsulated algorithms. Voreen offers various types of properties, ranging from primitive numeric types to complex rendering parameters such as 
camera position and transfer functions. Properties can be linked within and across processors to synchronize their values.

The strength of the data-flow concept lies in the flexible combinability of components. Since a processor's behavior is solely determined by its input data and property configuration, processors can be arbitrarily joined into networks, with the only restriction that connected ports must be of equal type. Moreover, there is no distinction between standard processors provided by the framework and custom processors created by external developers. This allows developers to focus on implementing new techniques while utilizing standard framework processors for common data processing, rendering, and user interaction tasks.

<p align="center">
  <img src="img/data_flow_concept.png" alt="Data Flow Concept" width="30%">
</p>

![data_flow_concept](https://github.com/user-attachments/assets/1e58e809-badd-47eb-91ab-72fa00087def)

---

## User Interface


### Main Window
The following screenshot shows a typical state of a VoreenVE session:

<p align="center">
  <img src="img/user_interface_img/main_window.png" alt="Main dindow" width="50%">
</p>

The green numbers indicate the main components:
1. The _network editor_ shows the current processor network and allows the user to modify it interactively.
2. The _canvas window_ shows the result produced by the current network. When there are multiple canvas processors in your network, also multiple canvas windows will appear.
3. The _processors list_ shows all available processors. These can be used to construct networks.
4. The _properties_ allow configuration of the selected processor.
5. The _volume container_ shows the currently loaded volumes.
6. The _debug console_ shows informations about the graphic card and informs the user about errors in the render path.

### Modes

Voreen can be used in _network mode_ and _application mode_. Rendering networks are constructed in the network mode. Switching to application mode hides the network editor and displays a larger visualization window. While the layout of the rendering network cannot be changed in application mode, it is still possible to modify properties of the processors in the network. However, property editing in the application mode is restricted to those properties, which have been set visible in the application mode configuration.

The same network as in [Main Window](#main-window) the in application mode looks like this:

<p align="center">
  <img src="img/user_interface_img/application_mode.png" alt="Application Mode" width="50%">
</p>


### Toolbar

The picture below shows the toolbar entries and their function.

<p align="center">
  <img src="img/user_interface_img/toolbar.png" alt="Toolbar" width="100%">
</p>

1. _New Workspace_ - Create a new empty workspace.
2. _Open Workspace..._ - Load an existing workspace.
3. _Save Workspace_ - Save the current workspace.
4. _Network Mode_ - Switch to network mode.
5. _Application Mode_ - Switch to application mode.
6. _Processors_ - Hide/show the processor list (only available in network mode).
7. _Properties_ - Hide/show the property view.
8. _Volumes_ - Hide/show information about the currently loaded volume data sets.
9. _Debug Console_ - Hide/show a debug console containing log messages.
10. _Input Mapping_ - Hide/show the currently set input mapping for handling keyboard and mouse events.
11. _Render Targets_ - Hide/show the render target view, which shows intermediate rendering results, useful for debugging.
12. _Rebuild Shaders_ - Rebuild all currently load shader programs, which allows runtime shader editing with external 
programs.
13. _Snapshot_ - Save the content of one of the canvases or the network to an image file.
14. _Animation_ - Create animations using camera paths and save these animations as videos.

### Canvas Interaction

Within each _canvas_ you can rotate the camera by moving the mouse in the window while pressing the left mouse button. Using the mouse wheel or moving the mouse up and down while pressing the right mouse button, zooms the visualization. 
Pressing SHIFT and the left button moves the scene.

<p align="center">
  <img src="img/user_interface_img/canvcas.png" alt="Canvas" width="60%">
</p>

### Properties

_Properties_ are used to configure the selected processor. Changes become visible immediately in the rendering output. The visibility of each property in the application mode can be configured via the application mode configuration under Tools -> Application Mode Config while in network mode. By default, properties are not visible in application mode. In
the application mode configuration, property groups can be created and properties can be added to these groups. The numbers in the application mode configuration for the individual properties are used to determine the order in which the properties appear in the application mode within the property group.

<p align="center">
  <img src="img/user_interface_img/app_mode_config.png" alt="Application Mode Config" width="60%">
</p>

### Processor List

The _processor list_ displays all available processors that can be used to build networks. You can search for processors by typing in the text box at the top. Furthermore, you can sort the list using the tool drop-down button, and the current code state of each processor is indicated by the colored dot. The text box in the bottom shows a brief description of the processor functionality.

<p align="center">
  <img src="img/user_interface_img/processor_list.png" alt="Processor List" width="60%">
</p>

### Loading Data Sets

To load a data set select the _VolumeSource_ processor in the network and click on the load volume button. After choosing a data file, the volume will be automatically loaded and integrated into the render path.

<p align="center">
  <img src="img/user_interface_img/load_volume_processor.png" alt="Load Volume Processor" width="60%">
</p>

### Render Target View

The _render target view_ can be used to inspect intermediate rendering results. A left-click enlarges a texture, a second click shrinks it again. With the context menu, alpha-channels and depth buffers can be accessed.

<p align="center">
  <img src="img/user_interface_img/render_target_view.png" alt="Render Target View" width="60%">
</p>

---

## Network Editor

The _network editor_ is a graphical interface for the creation and modification of Voreen networks in a simple and intuitive way.

### Main Components

The editor has about 20 different items the user can interact with. The most important ones will be explained here.

#### Processors

<p align="center">
  <img src="img/networt_editor_img/nwe_processors.png"  width="60%">
</p>

The image shows, from left to right, an unselected processor, a processor over which the mouse cursor is hovering, and aprocessor which was selected by mouse click in the editor.

<p align="center">
  <img src="img/networt_editor_img/nwe_processors2.png" width="60%">
</p>

A processor can have several kinds of ports: inports are located on the upper side of each processor item, outports are found on the lower side. Coprocessor inports are placed on the left and coprocessor outports on the right. The color of a port indicates its type. In general, only ports of the same color (i.e., the same type) can be connected.

The symbol in the right corner of a processor indicates an extra processor widget, e.g., the canvas of the _canvas_ processor. These widgets can be toggled by clicking this symbol.

<p align="center">
  <img src="img/networt_editor_img/networkeditor_ready_signs.png" width="60%">
</p>

A processor can have three different states: "ready", "not ready", and "not initialized" as seen from left to right in the image above.

| State            | Visual Highlighting | Meaning                                                                                                                                                                                                                   |
|------------------|---------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ready            | no sign             | The processor is ready to use. The `process()` function will be called during network evaluation.                                                                                                                         |
| not ready        | yellow warning sign | The `isReady()` function returns `false`. The `process()` function will not be called during evaluation, and the processor will not work properly. By default, this state indicates not connected ports of the processor or missing input data and can be fixed by connecting the missing ports. |
| not initialized  | red warning sign    | The `initialize()` function of the processor has not been called yet or has thrown an exception. After loading a network, each processor begins in this state. If the initialization fails, it remains in this state. It indicates an error (e.g., not compiled shaders) which makes proper functioning of the processor impossible. This state can normally not be fixed in the editor. |

For more information on the specific processor functions mentioned in the table see [INSERT LINK TO PROGRAMMING TUTORIALS]

<p align="center">
  <img src="img/networt_editor_img/networkeditor_rename.png" width="60%">
</p>

A processor can be renamed by selecting the processor and pressing `F2` or by using the context menu by right-clicking with the mouse on the processor item. The new name has to be unique in the network; otherwise, Voreen will add a number
to the name.

#### Properties

<p align="center">
  <img src="img/networt_editor_img/nwe_properties.png" width="60%">
</p>


_Properties_ of a processor are displayed by simple white rectangles with the property's name and its type written on them. To learn more about properties and how to interact with them, see [Linking Layers](#linking-layers).

#### Connections

_Connections_ can exist between ports and between properties. Normally, they are directed, indicated by an arrowhead on one side. An arrowhead on both sides represents a bidirectional connection.

<p align="center">
  <img src="img/networt_editor_img/nwe_connections.png" width="60%">
</p>

<p align="center">
  <img src="img/networt_editor_img/nwe_connections2.png" width="60%">
</p>

Like processors, connections can be unselected, hovered, or selected. In most cases, a color change informs the user if a connection can be made. Green means a connection is possible, whereas red indicates a connection is not possible. A yellow arrow is used for connections that can be created, but only with some modifications.

### Navigation

<p align="center">
  <img src="img/networt_editor_img/.png" width="60%">
</p>

The navigation in the network editor has been optimized since Voreen 4.1 to have better control by using two navigation modes in the upper left of the editor.

In arrow mode, items can be selected, processors can be moved, and connections can be built. This is the normal mode to modify and interact with the network.

To move the whole network, the hand cursor (button two) can be used. Alternatively, pressing `Shift` in the arrow mode will have the same result. In this mode, no interaction with the network is possible. The arrow keys of the keyboard areanother option to navigate.

When the network becomes bigger, it is necessary to zoom out. This can be achieved by using the `+` and `-` keys of the keyboard or by using the mouse wheel.

### Layouting

<p align="center">
  <img src="img/networt_editor_img/.png" width="60%">
</p>

The two buttons in the lower left of the editor are used to arrange the network items. By clicking the first button the network will be centered so that every processor of the network is visible on the screen. It is useful to get an 
overview of the entire network.

With Voreen 4.4 a new feature has been implemented to arrange the network processors automatically. Clicking the second 
button will heuristically arrange the network as shown in the example below.

<p align="center">
  <img src="img/networt_editor_img/.png" width="60%">
</p>

The user can change parameters of the heuristic in Options -> Settings -> Network Editor. Subnetworks can be arranged by
selecting the processor items to sort and open the context menu by right clicking the mouse and selecting "Sort 
Subnetwork".

### Data Flow Layer

<p align="center">
  <img src="img/networt_editor_img/.png" width="60%">
</p>

This is the main layer to build and modify a Voreen network. This layer is the default layer after starting Voreen. It 
can be selected by clicking the left button of the two buttons in the upper right corner. 

In order to build a  network, you can simply add new processors by dragging them from the [Processor List](#processor-list)
into the network editor. Processors can be connected via their different ports, however the port types have to match 
(different types are identifiable by their colors).

Ports are connected by pressing the left mouse button over an outport (located on the lower side of a processor) and 
dragging the appearing arrow to an inport (on the upper side of a processor). The arrow indicates whether a connection 
to the inport at the current mouse position is possible or not by changing its color to green respective red. Releasing 
the mouse button over a valid inport (green arrow) creates a connection.

Only in this layer processor items are movable.

### Linking Layers

<p align="center">
  <img src="img/networt_editor_img/nwe_linking_buttons.png" width="60%">
</p>

Beside the [Data Flow Layer](#data-flow-layer) this layer is the second main layer. It is divided into three sub layers,
which are explained beneath. All sub layers allow linking of properties.

<p align="center">
  <img src="img/networt_editor_img/nwe_property_links.png" width="60%">
</p>

Linking properties means to synchronize their values. If a property changes its value, the changed value will be 
propagated along the link in the indicated direction. For instance, a change of the left option property called 
`Slice Alignment` will set the value of the right option property but not the other way round. If a link is bidirectional
the properties are completely synchronized. In general all camera properties are linked bidirectionally to guarantee the
same camera settings for all renderings in the network.

Normally only properties of the same type can be linked. Properties of different types, e.g. camera and boolean, cannot 
be linked. An exception are properties that can be converted. For example, an integer property can be linked to a bool 
property by simple casting. 

#### General Linking

<p align="center">
  <img src="img/networt_editor_img/nwe_general_linking.png" width="60%">
</p>

This layer can be used to link properties and see which properties have already been linked.  By double-clicking a 
processor or clicking the small button in the upper left corner of the processor item a list of all linked properties of
this processor will appear with connections to their linked properties.

By pressing the left mouse button over a processor and dragging the appearing connection to another processor a new 
dialog will pop up.

<p align="center">
  <img src="img/networt_editor_img/nwe_property_dialog.png" width="60%">
</p>

In this dialog all properties of the two processors and their ports can be seen. By clicking a property and dragging the
appearing arrow to a property of the other processor a new link can be created. The color of the arrow indicates if a 
link between these properties is possible (see [Connection](#connections)). If the dialog is not closed via the ok button 
all changes will be discarded.

<p align="center">
  <img src="img/networt_editor_img/nwe_general_buttons.png" width="60%">
</p>

To keep the layer from becoming cluttered, the most common property links (i.e., camera and render size links) are hidden.
They can be shown by clicking on the first two buttons. The third button simply deletes all existing property links.

#### Camera Linking

<p align="center">
  <img src="img/networt_editor_img/nwe_camera_linking.png" width="60%">
</p>

This layer has the same functionality as the general linking layer except for the limitation to camera properties. Here,
only processors with cameras can be selected and linked.

<p align="center">
  <img src="img/networt_editor_img/nwe_camera_buttons.png" width="60%">
</p>

The first button toggles the auto camera linking, which is enabled by default. If a new processor is added to the network
and auto camera linking is enabled all camera properties of this processor will be linked bidirectionally to all other 
camera properties of the network.

The second button links all camera properties. So, if the auto linking is disabled, the user can control when the linking 
should take place.

The last button simply removes all camera property links.

All these actions can also be used on a selection of processors using the context menu.

#### Render Size Linkin 

<p align="center">
  <img src="img/networt_editor_img/nwe_rendersize_linking.png" width="60%">
</p>

This layer was designed to get an easy management of render size links. All render ports with a size origin property or 
size receive property are highlighted in this layer. Origins are red and receiver are green. Like connecting ports in the
[Data Flow Layer](#data-flow-layer) two properties can be linked. A render size link should always go from an origin to 
a receiver (red to green). It is also possible to connect origin with origin and receiver with receiver. Connections 
from receiver to origin are not possible.

<p align="center">
  <img src="img/networt_editor_img/nwe_rendersize_buttons.png" width="60%">
</p>

Like in the [Camera Layer](#camera-linking) the first button controls the auto linking. If it is enabled each render 
port of a new processor will be linked automatically. If the linking cannot be done automatically the user will be 
informed by a warning in the debug console.

The second button links all render size properties manually.

The third button removes all render size links from the network.

All actions can also be controled by the context menu.

### Stop Evaluator

<p align="center">
  <img src="img/networt_editor_img/evaluator.png" width="60%">
</p>

The button in the lower right corner of the editor indicates whether or not the network evaluator is enabled. By 
clicking `pause` the evaluator will be disabled and the render path will be stopped. It can be useful if connections are 
reconnected and expensive computations would be triggered. By clicking `play` the network will be evaluated again.

---

## Your First Workspace in Voreen

Voreen provides a flexible framework for creating dataflows (also referred to as data pipelines) tailored to your 
specific application. You can start building these in one of two ways:

- **From scratch**: Manually add and configure all necessary components, which requires familiarity with Voreen's 
processors but offers maximum flexibility.
- **Using sample workspaces**: Begin with one of Voreen's predefined examples and adapt it to your needs. This approach 
is more accessible but may require finding a sample that closely aligns with your goals.

### Building a Pipeline from Scratch

To create a simple pipeline, use the following processors: _VolumeSource_, _SliceViewer_, and _Canvas_. These 
components together create a straightforward dataflow:

<p align="center">
  <img src="img/simple_pipeline.png" alt="Simple Pipeline" width="30%">
</p>

In this setup:
- _VolumeSource_: Loads the dataset.
- _SliceViewer_: Processes the data and provides customizable properties.
- _Canvas_: Generates a visual output.

#### Example

To load a dataset:
1. Access the properties of _VolumeSource_.
2. Navigate to _Load Volume_ → Select `walnut.vvd`.

This pipeline renders a visual output of the loaded dataset. For instance, loading `walnut.vvd` produces the following 
result:

<p align="center">
  <img src="img/walnut.png" alt="Walnut Output" width="30%">
</p>

#### Expanding the Pipeline

You can enhance the pipeline by incorporating additional processors. For example:
- Adding _Background_ allows customization of the background color.
- Using _Splitter_ enables handling multiple datasets simultaneously.

The resulting pipeline might look like this:

<p align="center">
  <img src="img/simple2_pipeline.png" alt="Expanded Pipeline - Structure" width="30%">
  <img src="img/simple2_canvas.png" alt="Expanded Pipeline - Canvas" width="30%">
</p>


### Building a Pipeline Using Samples

Voreen also provides predefined sample workspaces, which can be accessed via:

**File → Open Workspaces → Workspaces**

For example, opening the _rendering-raycasting_ sample workspace yields the following layout:

<p align="center">
  <img src="img/raycasting_workspace.png" alt="Raycasting Workspace" width="30%">
</p>

#### Adapting the Workspace

Suppose you want to visualize flow data with a specific mask. You can modify the rendering-raycasting workspace as 
follows:

1. **Change the Data Source**:  
   In _VolumeSource_, replace `nucleon.vvd` with `aneurysm.vvd`.

2. **Integrate Vector Magnitude**:  
   Add the _VectorMagnitude_ processor after _VolumeSource_ and enable it in its properties to combine the dataset's
three channels into one.

3. **Adjust the Raycaster**:  
   In the _SingleVolumeRaycaster_ properties:
   - Change _Level of Detail_ to _Advanced_.
   - Set _Color Maps Presets_ to _Hot Metal_.
   - Switch _Compositing Output 1_ from _DVR_ to _MIP_.

After these adjustments, the workspace might look like this:

<p align="center">
  <img src="img/raycasting_workspaces_adjusted.png" alt="Adjusted Raycasting Workspace" width="30%">
</p>


#### Adding a Mask to the Pipeline

To combine the dataflow with a mask dataflow, follow these steps:

1. Add the following _processors_:
   - _VolumeSource_ (for the mask)
   - _IsosurfaceExtractor_
   - _GeometryRenderer_
   - _GeometryProcessor_
   - _Splitter_

   Combine them in the order listed, connecting the second input of the _Splitter_ to the _SingleVolumeRaycaster_.

2. Load `aneurysm-mask.vvd` into the new _VolumeSource_.

3. Configure the new processors:
   - In _IsosurfaceExtractor_, set _Isovalue_ to `0.04`.
   - In _GeometryRenderer_, choose a color and enable lighting.
   - In _Splitter_, enable _Overlay_ and select a grid color.

The final output will look like this:

<p align="center">
  <img src="img/raycasting_workspaces_adjusted2.png" alt="Final Adjusted Workspace" width="30%">
</p>

You can drag the black line in the canvas to adjust the view, revealing either the surface or the magnitudes.

---

This guide provides a solid foundation for getting started with Voreen workspaces, whether building pipelines from 
scratch or leveraging sample workspaces. Experimentation is encouraged to tailor the workflows to your specific needs.
