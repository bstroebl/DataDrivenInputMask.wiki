### Menu
_DataDrivenInputMask_ adds a menu into QGIS' _Vector_ menu with four submenus:
* _Initialize Layer_ creates the masks for the active layer and adds a layer action _showDdForm_
* _Show Input Form_ opens the input mask for the selected feature(s) in the active layer; the layer is initialized if needed
* _Show Search Form_ opens the search mask for the active layer; the layer is initialized if needed
* _Configure Mask_ lets you edit some dedicated tables stored in _public_ that hold information on the look of the mask (see next section).

### Configuration of masks
Configuration includes: 
* choosing your own labels instead of the field name
* creating tabs and assigning fields to them
* arranging the order of fields in the tab (without configuration the fields are ordered according to their creation time)
* skipping (hiding) fields: field is not shown in the mask (e.g. primary keys that get a default value anyways)
* setting a field's min/max values 
* (new in version 0.9.0) disable fields: field is shown in the mask but its contents cannot be edited (e.g. primary keys that get a default value anyways)

How to do it: Activate a layer, click _Configure mask_ and add your desired tabs and field specs. If you add only one tab and leave tab_alias empty the default tab will be created. **Caution**: if you add only some of the fields of the table they will be shown on top because their field_order is specified, whereas the field_order of the rest is not.

See [[Configuration of masks]] for details.

### Layer action
Each initialized layer gets a layer action _showDdForm_ (or its local translation if available). When this action is active and any feature in the layer is clicked on the input mask for this feature is opened. If the layer can be edited it is immediately put into editing mode thus any changes to the feature are directly saved to the layer (**no undo**).
