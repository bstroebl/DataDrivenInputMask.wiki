_DataDrivenInputMask_ is a QGIS plugin that automagically creates input masks for PostgreSQL layers.
All table constraints (notNull, foreign keys etc.) are taken into account.
The user can edit any data contained in related tables, too (n-2m relations).

### New in version 0.5.0
**Warning: api has changed in 0.5.0**; initLayer-parameter _searchFields_ has been changed to _noSearchFields_. Any field included does not show in the search mask, all others do.

Version 0.5.0 is a major step. Now it is possible to create custom masks without writing a plugin in which you pass configuration values to DdManager's initLayer method. Just configure your mask in the database itself.

How to do it: Activate a layer, choose "Configure mask" and add your desired tabs and field specs.