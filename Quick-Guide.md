## General ##

When properly installed the skin menu in the main Maya rigging menu bar contains the new menu items named **Paint Smooth Weights Tool** and **Paint Transfer Weights Tool**.

Select the mesh and activate the tool.
LMB-drag on the mesh to smooth the skin cluster weights. The mesh needs to be selected when activating the tool.

For the _brTransferWeights_ tool open the tool settings and select a source and destination influence by multi-selecting the items in the influence list. The direction of the transfer can be set with the button between the two influence fields (arrow indicating the direction).

### Brush size ###
MMB-drag the mouse left or right to adjust the size of the brush.

### Brush strength ###
MMB-drag the mouse up or down to adjust the strength of the brush.

### Select vertices ###
Shift-drag to select vertices to limit the area of the smoothing effect.

### Deselect vertices ###
Ctrl-drag to deselect vertices from the current selection.

### Clear the vertex selection ###
Shift+Ctrl+LMB to clear the current vertex selection.

See [Tool Settings](https://github.com/IngoClemens/brSmoothWeights/wiki/Tool-Settings) for the list of tool settings.

## Note ##
The brush circle only displays when the mouse button is pressed. This is due to a missing Qt implementation and still needs to be addressed.