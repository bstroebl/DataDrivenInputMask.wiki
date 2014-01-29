**Warning: api has changed in 0.6.0**; initLayer-parameter _minMax_ has been changed to str values.

### Min and max values for date fields, too
Simply pass {"myDateField":["minDate", "maxDate"]} to initLayer or configure in the config table dd_field via menu _Vector_ - _DataDrivenInputMask_ - _Configure mask_ (make the layer to configure the active layer).

Concrete dates must be formatted "yyyy-MM-dd"; to use the current date pass "today".

### Config tables altered
Min and max values for fields are now stored in varchar fields. This change in the data structure is done automatically at the first launch of the configuration.

### Better handling of null
If a value is null (null box is ticked) the input element itself now shows this more clearly: text input and combo boxes are empty, date input shows the max date.

If null is unchecked and the field has a default value, this default value is immediately set.

### Bugs fixed
Search does not work on n2m list.
