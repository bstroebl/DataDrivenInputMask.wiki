### Menu
_DataDrivenInputMask_ adds a menu into QGIS' _Vector_ menu with four submenus:
* _Initialize Layer_ creates the masks for the active layer and adds a layer action _showDdForm_
* _Show Input Form_ opens the input mask for the selected feature(s) in the active layer; the layer is initialized if needed
* _Show Search Form_ opens the search mask for the active layer; the layer is initialized if needed
* _Configure Mask_ lets you edit some dedicated tables stored in _public_ that hold information on the look of the mask: group your input fields in tabs, change oder of fields in the mask, label fields, hide fields

### Layer action
Each initialized layer gets a layer action _showDdForm_. When this action is active and any feature in the layer is clicked on the input mask for this feature is opened. If the layer can be edited it is automatically put into editing mode thus any changes to the feature are directly saved to the layer (**no undo**).
