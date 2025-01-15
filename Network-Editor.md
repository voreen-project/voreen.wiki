## Linking Layers

![nwe_linking_buttons](https://github.com/user-attachments/assets/b16a0029-7452-46c1-bab4-f64be4d9009c)

Beside the [Data Flow Layer](getting-started#data-flow-layer) this layer is the second main layer. It is divided into three sub layers,
which are explained beneath. All sub layers allow linking of properties.

![nwe_property_links](https://github.com/user-attachments/assets/3675b187-5a14-443d-81b5-a77a553412b0)

Linking properties means to synchronize their values. If a property changes its value, the changed value will be 
propagated along the link in the indicated direction. For instance, a change of the left option property called 
`Slice Alignment` will set the value of the right option property but not the other way round. If a link is bidirectional
the properties are completely synchronized. In general all camera properties are linked bidirectionally to guarantee the
same camera settings for all renderings in the network.

Normally only properties of the same type can be linked. Properties of different types, e.g. camera and boolean, cannot 
be linked. An exception are properties that can be converted. For example, an integer property can be linked to a bool 
property by simple casting. 

### General Linking

![nwe_general_linking](https://github.com/user-attachments/assets/4b51258e-2f8f-4312-b5df-0e5ab114a4e7)

This layer can be used to link properties and see which properties have already been linked.  By double-clicking a 
processor or clicking the small button in the upper left corner of the processor item a list of all linked properties of
this processor will appear with connections to their linked properties.

By pressing the left mouse button over a processor and dragging the appearing connection to another processor a new 
dialog will pop up.

![nwe_property_dialog](https://github.com/user-attachments/assets/f66d7812-831a-43eb-99af-47c2326f8fd6)

In this dialog all properties of the two processors and their ports can be seen. By clicking a property and dragging the
appearing arrow to a property of the other processor a new link can be created. The color of the arrow indicates if a 
link between these properties is possible (see [Connection](getting-started#connections)). If the dialog is not closed via the ok button 
all changes will be discarded.

![nwe_general_buttons](https://github.com/user-attachments/assets/d079d885-33ec-4152-89ef-42066040432f)

To keep the layer from becoming cluttered, the most common property links (i.e., camera and render size links) are hidden.
They can be shown by clicking on the first two buttons. The third button simply deletes all existing property links.

### Camera Linking

![nwe_camera_linking](https://github.com/user-attachments/assets/fcf8e6dc-54a9-4bb2-9083-15af110774fa)

This layer has the same functionality as the general linking layer except for the limitation to camera properties. Here, only processors with cameras can be selected and linked.

![nwe_camera_buttons](https://github.com/user-attachments/assets/0199ebc4-8de6-401d-be34-2d9ff6141377)

The first button toggles the auto camera linking, which is enabled by default. If a new processor is added to the networkand auto camera linking is enabled all camera properties of this processor will be linked bidirectionally to all other camera properties of the network.

The second button links all camera properties. So, if the auto linking is disabled, the user can control when the linking should take place.

The last button simply removes all camera property links.

All these actions can also be used on a selection of processors using the context menu.

### Render Size Linkin 

![nwe_rendersize_linking](https://github.com/user-attachments/assets/fb2b1f49-409a-4d02-9bed-352aa2841037)

This layer was designed to get an easy management of render size links. All render ports with a size origin property or size receive property are highlighted in this layer. Origins are red and receiver are green. Like connecting ports in the[Data Flow Layer](getting-started#data-flow-layer) two properties can be linked. A render size link should always go from an origin to a receiver (red to green). It is also possible to connect origin with origin and receiver with receiver. Connections from receiver to origin are not possible.

![nwe_camera_buttons](https://github.com/user-attachments/assets/c87d2fae-bb9d-4383-a7a2-0bd25c84b749)

Like in the [Camera Linking](#camera-linking) the first button controls the auto linking. If it is enabled each render port of a new processor will be linked automatically. If the linking cannot be done automatically the user will be informed by a warning in the debug console.

The second button links all render size properties manually.

The third button removes all render size links from the network.

All actions can also be controled by the context menu.