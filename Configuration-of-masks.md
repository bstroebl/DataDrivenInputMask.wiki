As configuration of masks through the configuration tables has evolved over serveral releases this page is dedicated to all that you should know about it.

### How to do it 
Activate a layer, click _Configure mask_ from the _Vector_ - _DataDrivenInputMask_ menu and add your desired tabs and field specs. The settings are applied to the mask after you initialize your layer the next time.

### Tabs
Add as many tabs as you need to structure your mask. Do not forget to add fields to the tab. If you add only one tab and leave tab_alias empty the default tab will be created. 

### Fields
Define the behaviour of the fields' input widgets

* **field_alias**: set an alias for the widget instead of using the default (field name)
* **field_skip**: skip (hide) a field (e.g. primary keys that get a default value anyways)
* **field_search**: include the field in the search mask
* **field_order**: arrange the order of fields within the tab (without configuration the fields are ordered according to their creation time)
* **field_min**/**field_max**: set a field's min/max values. This applies to integer/decimal/date fields only. You may set min and max or only one of them.   
To set a min/max value for date fields, add the date formatted "yyyy-MM-dd", e.g. `2015-01-31`; to use the current date enter `today`; to use a time span in days relative to today enter `today + <amount_days>` or `today - <amount_days>`,  
e.g. `today + 30`.
* **field_enabled**: enable or disable a field (e.g. primary keys that get a default value anyways)
* **field_multiline**: if the field is a varchar or text field, make it multiline
* **lookup_field** (since Version 2.2): If the field contains a foreign key to a lookup table, input the name of the field in the lookup table containing the values to be displayed in the combo box.
* **where_clause** (since Version 2.2): If the field contains a foreign key to a lookup table, input an SQL-WHERE clause (without the WHERE keyword!) to filter the values available in the combo box similar to QGIS' layer filter, e.g. `id IN (10,11,12)`. Be careful when introducing the `where_clause` ex post, already saved values not beeing included in the filter are not displayed any more, instead the top most entry is displayed.

**Caution**: if you add only some of the fields of the table they will be shown on top because their field_order is specified, whereas the field_order of the rest is not.

### Configuration throughout the plugin

Any configuration stored in the configuration tables is always used whereever suitable. Thus table headers in DdN2mTableWidgets are identical with the labels shown in the mask for the same layer.