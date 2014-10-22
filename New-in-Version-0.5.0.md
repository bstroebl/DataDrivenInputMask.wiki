**Warning: api has changed in 0.5.0**; initLayer-parameter _searchFields_ has been changed to _noSearchFields_. Any field included does not show in the search mask, all others do.

### Configure your own masks without any programming
Version 0.5.0 is a major step. Now it is possible to create custom masks without writing a plugin (in which you pass configuration values to DdManager's initLayer method). Just configure your mask in the database itself.

Configuration includes: 
* choosing your own labels instead of the field name
* creating tabs and assigning fields to them
* arranging the order of fields in the tab
* hiding fields (e.g. primary keys that get a default value anyways)
* setting a field's min/max values 

How to do it: Activate a layer, choose "Configure mask" and add your desired tabs and field specs. If you add only one tab and leave tab_alias empty the default tab will be created. **Caution**: if you add only some of the fields they will be shown on top because their field_order is specified, whereas the field_order of the rest is not.

### Menus have been moved
Following a general rule in QGIS, plugin menus should be put into the appropriate main menu. Therefore the menu for DataDrivenInputMask has been moved to the "Vector" menu.