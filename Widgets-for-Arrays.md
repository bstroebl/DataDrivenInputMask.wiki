The plugin supports PostgreSQL arrays of the same data types as it does for [[simple widgets|Simple Widgets]].

![widget for an integer array](images/array.png)

widget for an integer array

### Features
* You can add, delete and edit elements in an array.
* Arrays can hold `NULL` values in order to have a certain number of elements in the array.
* Arrays can be totally empty (`NULL`) if there is no NotNULL-constraint defined on the field.
* You can [[configure|Configuration of masks]] input widgets for arrays in exactly the same way as you do for normal fields, including min/max values.
* You can search for features where at least one of its array elements follow a certain criterion (`ANY`).
* You can search for features where all array elements follow a certain criterion (`ALL`).

Refer to the [PostgreSQL's documentation](http://www.postgresql.org/docs/current/static/arrays.html) on how to define arrays and how to search in them.