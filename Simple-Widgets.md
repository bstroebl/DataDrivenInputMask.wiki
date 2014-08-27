Simple widgets are one-line widgets for input of e.g. strings, numbers or dates. If the field in the database is defined to be `not null`, the value can be set to null upon checking _null_.

###String input
Simply type the string you want in the provided field.
###Number input (integer or decimal numbers)
Simply type the number into the field. Local settings for group and decimal separators are applied, so if you set the decimal separator on your computer to `,` you must not use `.`. Any number saved is displayed in the same way in the first place (with group separator and decimal separator). The group separator may be placed anywhere, it is simply ignored.
###Foreign key input (normally integer)
Foreign keys are input via combo boxes. Upon typing into the combo box the first matching input value is highlighted.
###Date input
For date input a calendar widget is provided; the date is displayed according to your local settings.
###Boolean input
Check or uncheck the box to save `true` or `false`.
