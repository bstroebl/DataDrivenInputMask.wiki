### Editing mode and committing of changes is handled more cleanly

**Any layer** where the user has INSERT, UPDATE and DELETE rights **is immediately put into editing mode** upon opening the mask, the OK button is visible and active. 
If the user does not have INSERT, UPDATE and DELETE rights the layer is not put into editing mode and the OK button is invisible. This behaviour is identical to the behaviour of QGIS' standard mask (except for putting the layer into editing mode, of course :).

As in previous versions clicking the OK button in the DataDrivenInputMask commits any changes to the layer (**no undo!**). If the mask is opened for a layer that already has pending changes, the user is asked to save or discard the changes or abort the opening of the mask (similar to QGIS' default behaviour when toggling the editing status). Thus no previous changes (which might have an undo) are committed. This behaviour can be overridden by passing `askForSave = False` to DdManager's showFeatureForm when writing your own plugin.

Changes in simple n-to-m relations (DdN2mListWidget, DdN2mTreeWidget) are saved upon clicking on OK, whereas changes in DdN2mTableWidgets are saved immediately.

### New userclass DdN2mCheckableTableWidget

This new class which can be used in custom uis is similar to DdN2mListWidget and DdN2mTreeWidget as desired features are ticked to add a relation. Upon ticking, the mask for the relation table is opened to add further values. As this is a custom widget a catalog field (from the related table) can be defined which reduces the choice in the DdN2mCheckableTableWidget to those features belonging to the catalog.

![DdN2mCheckableTableWidget](images/n2m_checkabletable.png)

new DdN2mCheckableTableWidget

See the [[Widgets-for-n-2-m-Relations]] for a detailed discussion of n-to-m classes. 

All user classes are in a new package called userclass. Current user classes are
* DdN2mCheckableTableWidget
* DdPushButton

### Further improvements of min and max values for date fields

Now a time span in days relative to today can be set. To use this new feature pass `today + <amount_days>` or `today - <amount_days>` as min or max value, e.g. `today + 30`.

### Configuration throughout the plugin

Any configuration stored in the configuration tables is always used whereever suitable. Thus table headers in DdN2mTableWidgets are identical with the labels shown in the mask for the same layer.