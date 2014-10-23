**Warning: api has changed in 0.5.0**; initLayer-parameter _searchFields_ has been changed to _noSearchFields_. Any field included does not show in the search mask, all others do.

### Configure your own masks without any programming
Version 0.5.0 is a major step. Now it is possible to create custom masks without writing a plugin (in which you pass configuration values to DdManager's initLayer method). Just configure your mask in the database itself.
See [[Usage]] for details on how to do this.

### Menus have been moved
Following a general rule in QGIS, plugin menus should be put into the appropriate main menu. Therefore the menu for DataDrivenInputMask has been moved to the "Vector" menu.